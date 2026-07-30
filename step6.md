# Phase 6 — Install Jenkins Natively and Required Tools

This phase configures only:

```text
jenkins-vm
```

It installs:

* Jenkins LTS directly on the VM as a `systemd` service.
* OpenJDK 21.
* GitLab CLI: `glab`.
* Ansible for Jenkins jobs.
* Docker access for the `jenkins` user.
* Git, SSH and other pipeline utilities.

Current Jenkins LTS requires Java 21 or Java 25. The official Debian package creates the `jenkins` user, installs a systemd service and normally runs Jenkins on port `8080`. ([Jenkins][1])

---

## Step 1 — Open and verify your project

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate
```

Confirm Jenkins VM is reachable:

```bash
ansible service_jenkins -m ansible.builtin.ping
```

Confirm Docker is already installed:

```bash
ansible service_jenkins \
  -m ansible.builtin.command \
  -a "docker --version"
```

---

## Step 2 — Configure Jenkins role defaults

Open:

```bash
nano roles/jenkins/defaults/main.yml
```

Replace the content with:

```yaml
---
jenkins_java_package: "openjdk-21-jre"
jenkins_http_port: 8080

# Keep Jenkins private until Nginx and HTTPS are configured.
jenkins_listen_address: "127.0.0.1"

jenkins_home: "/var/lib/jenkins"
jenkins_user: "jenkins"
jenkins_group: "jenkins"

jenkins_java_initial_memory: "512m"
jenkins_java_maximum_memory: "2048m"

jenkins_required_packages:
  - ca-certificates
  - curl
  - fontconfig
  - git
  - gnupg
  - jq
  - openssh-client
  - pipx
  - python3
  - python3-pip
  - python3-venv
  - rsync
  - unzip
  - wget
  - zip

# Current pinned GitLab CLI release.
glab_version: "1.109.0"

glab_architecture_map:
  x86_64: "amd64"
  aarch64: "arm64"
```

GitLab distributes official Linux `.deb` release files for `glab`; version `1.109.0` is available for AMD64 and ARM64. ([GitLab][2])

---

## Step 3 — Create the Jenkins systemd override

Create the template directory:

```bash
mkdir -p roles/jenkins/templates
```

Open:

```bash
nano roles/jenkins/templates/override.conf.j2
```

Paste:

```ini
# Managed by Ansible.

[Service]
Environment="JAVA_OPTS=-Djava.awt.headless=true -Xms{{ jenkins_java_initial_memory }} -Xmx{{ jenkins_java_maximum_memory }}"
Environment="JENKINS_PORT={{ jenkins_http_port }}"
Environment="JENKINS_OPTS=--httpListenAddress={{ jenkins_listen_address }}"
```

This binds Jenkins to `127.0.0.1`, so port `8080` is not directly accessible from the internet. Nginx will proxy to Jenkins during the domain and HTTPS phase. Jenkins recommends binding the application to localhost when it is placed behind a reverse proxy. ([Jenkins][3])

---

## Step 4 — Create Jenkins handlers

Open:

```bash
nano roles/jenkins/handlers/main.yml
```

Paste:

```yaml
---
- name: Restart Jenkins
  ansible.builtin.systemd_service:
    name: jenkins
    state: restarted
    enabled: true
    daemon_reload: true
```

---

## Step 5 — Create Jenkins role tasks

Open:

```bash
nano roles/jenkins/tasks/main.yml
```

Replace everything with:

```yaml
---
- name: Validate Jenkins operating system
  ansible.builtin.assert:
    that:
      - ansible_os_family == "Debian"
    fail_msg: >-
      This Jenkins role currently supports Debian-family systems only.
      Detected {{ ansible_distribution }}.

- name: Validate supported CPU architecture
  ansible.builtin.assert:
    that:
      - ansible_architecture in glab_architecture_map
    fail_msg: >-
      Unsupported CPU architecture for GLab:
      {{ ansible_architecture }}

- name: Install Jenkins prerequisites
  ansible.builtin.apt:
    name: "{{ jenkins_required_packages }}"
    state: present
    update_cache: true

- name: Install Java for Jenkins
  ansible.builtin.apt:
    name: "{{ jenkins_java_package }}"
    state: present

- name: Create APT keyring directory
  ansible.builtin.file:
    path: /etc/apt/keyrings
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Install Jenkins repository signing key
  ansible.builtin.get_url:
    url: >-
      https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
    dest: /etc/apt/keyrings/jenkins-keyring.asc
    owner: root
    group: root
    mode: "0644"

- name: Configure Jenkins LTS repository
  ansible.builtin.apt_repository:
    repo: >-
      deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]
      https://pkg.jenkins.io/debian-stable binary/
    filename: jenkins
    state: present
    update_cache: true

- name: Install Jenkins LTS package
  ansible.builtin.apt:
    name: jenkins
    state: present
    update_cache: true

- name: Add Jenkins user to Docker group
  ansible.builtin.user:
    name: "{{ jenkins_user }}"
    groups:
      - docker
    append: true
  notify: Restart Jenkins

- name: Create Jenkins SSH directory
  ansible.builtin.file:
    path: "{{ jenkins_home }}/.ssh"
    state: directory
    owner: "{{ jenkins_user }}"
    group: "{{ jenkins_group }}"
    mode: "0700"

- name: Create Jenkins configuration directory
  ansible.builtin.file:
    path: "{{ jenkins_home }}/.config"
    state: directory
    owner: "{{ jenkins_user }}"
    group: "{{ jenkins_group }}"
    mode: "0750"

- name: Create systemd override directory
  ansible.builtin.file:
    path: /etc/systemd/system/jenkins.service.d
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Configure Jenkins systemd service
  ansible.builtin.template:
    src: override.conf.j2
    dest: /etc/systemd/system/jenkins.service.d/override.conf
    owner: root
    group: root
    mode: "0644"
  notify: Restart Jenkins

- name: Create global pipx directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    owner: root
    group: root
    mode: "0755"
  loop:
    - /opt/pipx
    - /usr/local/bin

- name: Install Ansible globally with pipx
  ansible.builtin.command:
    cmd: pipx install --include-deps ansible
    creates: /usr/local/bin/ansible
  environment:
    PIPX_HOME: /opt/pipx
    PIPX_BIN_DIR: /usr/local/bin

- name: Set GLab package filename
  ansible.builtin.set_fact:
    glab_package_filename: >-
      glab_{{ glab_version }}_linux_{{
      glab_architecture_map[ansible_architecture] }}.deb

- name: Download verified GLab Debian package
  ansible.builtin.get_url:
    url: >-
      https://gitlab.com/gitlab-org/cli/-/releases/v{{ glab_version
      }}/downloads/{{ glab_package_filename }}
    dest: "/tmp/{{ glab_package_filename }}"
    mode: "0644"
    checksum: >-
      sha256:https://gitlab.com/gitlab-org/cli/-/releases/v{{
      glab_version }}/downloads/checksums.txt

- name: Install GLab Debian package
  ansible.builtin.apt:
    deb: "/tmp/{{ glab_package_filename }}"
    state: present

- name: Enable and start Jenkins
  ansible.builtin.systemd_service:
    name: jenkins
    state: started
    enabled: true
    daemon_reload: true

- name: Apply pending Jenkins handlers
  ansible.builtin.meta: flush_handlers

- name: Wait for Jenkins port
  ansible.builtin.wait_for:
    host: "{{ jenkins_listen_address }}"
    port: "{{ jenkins_http_port }}"
    delay: 5
    timeout: 300
    state: started

- name: Verify Jenkins web interface locally
  ansible.builtin.uri:
    url: >-
      http://{{ jenkins_listen_address }}:{{ jenkins_http_port }}/login
    method: GET
    status_code:
      - 200
      - 403
    return_content: false
  register: jenkins_http_check
  retries: 20
  delay: 5
  until: jenkins_http_check.status in [200, 403]

- name: Check Java version
  ansible.builtin.command:
    cmd: java -version
  register: jenkins_java_result
  changed_when: false

- name: Check Jenkins service status
  ansible.builtin.command:
    cmd: systemctl is-active jenkins
  register: jenkins_service_result
  changed_when: false

- name: Check Docker access as Jenkins user
  ansible.builtin.command:
    cmd: docker info
  become: true
  become_user: "{{ jenkins_user }}"
  environment:
    HOME: "{{ jenkins_home }}"
  register: jenkins_docker_result
  changed_when: false

- name: Check Docker Compose as Jenkins user
  ansible.builtin.command:
    cmd: docker compose version
  become: true
  become_user: "{{ jenkins_user }}"
  environment:
    HOME: "{{ jenkins_home }}"
  register: jenkins_compose_result
  changed_when: false

- name: Check Ansible as Jenkins user
  ansible.builtin.command:
    cmd: ansible --version
  become: true
  become_user: "{{ jenkins_user }}"
  environment:
    HOME: "{{ jenkins_home }}"
  register: jenkins_ansible_result
  changed_when: false

- name: Check GLab as Jenkins user
  ansible.builtin.command:
    cmd: glab --version
  become: true
  become_user: "{{ jenkins_user }}"
  environment:
    HOME: "{{ jenkins_home }}"
  register: jenkins_glab_result
  changed_when: false

- name: Display Jenkins installation summary
  ansible.builtin.debug:
    msg:
      - "Jenkins service: {{ jenkins_service_result.stdout }}"
      - "Jenkins URL locally: http://127.0.0.1:{{ jenkins_http_port }}"
      - "{{ jenkins_compose_result.stdout }}"
      - "{{ jenkins_ansible_result.stdout_lines[0] }}"
      - "{{ jenkins_glab_result.stdout }}"
      - "Jenkins user can access Docker successfully."
```

Ansible recommends isolated installation through `pipx` where appropriate. Jenkins’s official installation sequence also recommends installing Java before the Jenkins package. ([Ansible Documentation][4])

> Adding `jenkins` to the Docker group allows Jenkins pipelines to run Docker without `sudo`. Docker group membership effectively provides root-level control over the machine, so do not give Jenkins jobs to untrusted users.

---

## Step 6 — Create the Phase 6 playbook

Open:

```bash
nano playbooks/install-jenkins.yml
```

Paste:

```yaml
---
- name: Install Jenkins and pipeline tools
  hosts: service_jenkins
  become: true
  gather_facts: true

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  pre_tasks:
    - name: Wait for Jenkins VM connection
      ansible.builtin.wait_for_connection:
        timeout: 180

    - name: Confirm target machine
      ansible.builtin.debug:
        msg: "Installing Jenkins natively on {{ inventory_hostname }}"

  roles:
    - role: jenkins

  post_tasks:
    - name: Confirm Jenkins VM remains reachable
      ansible.builtin.ping:

    - name: Display completion message
      ansible.builtin.debug:
        msg: "Phase 6 completed on {{ inventory_hostname }}"
```

---

## Step 7 — Validate the files

Run YAML checks:

```bash
yamllint roles/jenkins/defaults/main.yml
yamllint roles/jenkins/tasks/main.yml
yamllint roles/jenkins/handlers/main.yml
yamllint playbooks/install-jenkins.yml
```

Run syntax check:

```bash
ansible-playbook \
  playbooks/install-jenkins.yml \
  --syntax-check
```

Expected:

```text
playbook: playbooks/install-jenkins.yml
```

Run Ansible Lint:

```bash
ansible-lint playbooks/install-jenkins.yml
```

---

## Step 8 — Install Jenkins

Run:

```bash
ansible-playbook \
  playbooks/install-jenkins.yml \
  -v
```

A successful result should end with:

```text
PLAY RECAP
jenkins-vm : ok=... changed=... unreachable=0 failed=0
```

---

## Step 9 — Verify Jenkins service

```bash
ansible service_jenkins \
  --become \
  -m ansible.builtin.command \
  -a "systemctl status jenkins --no-pager"
```

Check Java:

```bash
ansible service_jenkins \
  -m ansible.builtin.command \
  -a "java -version"
```

Check Jenkins port:

```bash
ansible service_jenkins \
  --become \
  -m ansible.builtin.shell \
  -a "ss -lntp | grep 8080"
```

Expected binding:

```text
127.0.0.1:8080
```

Check installed tools:

```bash
ansible service_jenkins \
  -m ansible.builtin.shell \
  -a "docker --version && docker compose version && ansible --version && glab --version"
```

---

## Step 10 — Verify tools as the Jenkins user

```bash
ansible service_jenkins \
  --become \
  --become-user jenkins \
  -m ansible.builtin.command \
  -a "docker ps"
```

```bash
ansible service_jenkins \
  --become \
  --become-user jenkins \
  -m ansible.builtin.command \
  -a "docker compose version"
```

```bash
ansible service_jenkins \
  --become \
  --become-user jenkins \
  -m ansible.builtin.command \
  -a "ansible --version"
```

```bash
ansible service_jenkins \
  --become \
  --become-user jenkins \
  -m ansible.builtin.command \
  -a "glab --version"
```

All commands must succeed without `Permission denied`.

---

## Step 11 — Get the initial Jenkins password

Run:

```bash
ansible service_jenkins \
  --become \
  -m ansible.builtin.command \
  -a "cat /var/lib/jenkins/secrets/initialAdminPassword"
```

Copy the password privately. Do not commit or share it.

---

## Step 12 — Open Jenkins through an SSH tunnel

Get the Jenkins public IP:

```bash
gcloud compute instances describe jenkins-vm \
  --zone=asia-southeast2-a \
  --format="get(networkInterfaces[0].accessConfigs[0].natIP)"
```

Create the tunnel:

```bash
ssh \
  -L 8080:127.0.0.1:8080 \
  -i ~/.ssh/id_ed25519 \
  ansible@JENKINS_PUBLIC_IP
```

Keep that terminal open, then visit in your Windows browser:

```text
http://localhost:8080
```

Enter the initial administrator password.

For now, you may confirm that the unlock page loads, but avoid completing extensive manual configuration. We will automate the main Jenkins configuration and integrations in a later phase.

---

## Step 13 — Test idempotence

Run the playbook again:

```bash
ansible-playbook playbooks/install-jenkins.yml
```

The second execution should mostly show:

```text
ok
```

It should not reinstall Jenkins, recreate directories or repeatedly restart the service without a change.

---

## Step 14 — Save Phase 6

```bash
git add .
git commit -m "Install Jenkins and pipeline dependencies"
```

## Phase 6 completion checklist

```text
✓ Jenkins installed natively
✓ Jenkins runs as a systemd service
✓ Java 21 installed
✓ Jenkins listens on 127.0.0.1:8080
✓ Jenkins starts automatically
✓ Jenkins user can run Docker
✓ Jenkins user can run Docker Compose
✓ Jenkins user can run Ansible
✓ Jenkins user can run glab
✓ Initial Jenkins unlock page works
```

The next phase is **Phase 7 — deploy SonarQube and PostgreSQL with Docker Compose on the SonarQube VM**.

[1]: https://www.jenkins.io/doc/book/platform-information/support-policy-java/?utm_source=chatgpt.com "Java Support Policy"
[2]: https://gitlab.com/gitlab-org/cli/-/releases?utm_source=chatgpt.com "Releases · GitLab.org / cli · GitLab"
[3]: https://www.jenkins.io/doc/book/system-administration/systemd-services/?utm_source=chatgpt.com "Managing systemd services"
[4]: https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html?utm_source=chatgpt.com "Installing Ansible — Ansible Community Documentation"
