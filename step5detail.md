# Phase 5 — Install Docker, Docker Compose and Portainer

This phase installs on **all three VMs**:

```text
Jenkins VM   → Docker + Compose + Portainer
SonarQube VM → Docker + Compose + Portainer
Nexus VM     → Docker + Compose + Portainer
```

Docker’s official Debian repository provides `docker-ce`, `containerd.io`, Buildx and the Docker Compose plugin. Portainer’s supported Docker deployment uses the `portainer/portainer-ce:lts` image with a persistent data volume. ([Docker Documentation][1])

## 1. Open the project

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate
```

Confirm all hosts are accessible:

```bash
ansible all -m ansible.builtin.ping
```

---

## 2. Confirm the Docker Ansible collection

```bash
ansible-galaxy collection list community.docker
```

Verify the Compose v2 module:

```bash
ansible-doc community.docker.docker_compose_v2
```

The module directly uses the Docker Compose CLI plugin and requires Compose 2.18 or newer. ([Ansible Documentation][2])

---

## 3. Configure Docker role defaults

Open:

```bash
nano roles/docker/defaults/main.yml
```

Paste:

```yaml
---
docker_packages:
  - docker-ce
  - docker-ce-cli
  - containerd.io
  - docker-buildx-plugin
  - docker-compose-plugin

docker_conflicting_packages:
  - docker.io
  - docker-compose
  - docker-doc
  - docker-buildx
  - podman-docker
  - containerd
  - runc

docker_users:
  - "{{ ansible_user }}"

docker_architecture_map:
  x86_64: amd64
  aarch64: arm64
  armv7l: armhf

docker_log_max_size: "10m"
docker_log_max_files: "3"
```

---

## 4. Create the Docker repository template

Create the template directory:

```bash
mkdir -p roles/docker/templates
```

Open:

```bash
nano roles/docker/templates/docker.sources.j2
```

Paste:

```text
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: {{ ansible_distribution_release }}
Components: stable
Architectures: {{ docker_architecture_map.get(ansible_architecture, ansible_architecture) }}
Signed-By: /etc/apt/keyrings/docker.asc
```

This follows Docker’s current Debian repository format using `/etc/apt/keyrings/docker.asc` and a Deb822 `.sources` file. ([Docker Documentation][1])

---

## 5. Create Docker daemon configuration

Open:

```bash
nano roles/docker/templates/daemon.json.j2
```

Paste:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "{{ docker_log_max_size }}",
    "max-file": "{{ docker_log_max_files }}"
  }
}
```

Log rotation prevents container JSON logs from continually consuming disk space. ([Docker Documentation][3])

---

## 6. Create Docker handlers

Open:

```bash
nano roles/docker/handlers/main.yml
```

Paste:

```yaml
---
- name: Restart Docker
  ansible.builtin.systemd_service:
    name: docker
    state: restarted
    enabled: true
    daemon_reload: true
```

---

## 7. Create Docker role tasks

Open:

```bash
nano roles/docker/tasks/main.yml
```

Replace everything with:

```yaml
---
- name: Validate Docker operating system
  ansible.builtin.assert:
    that:
      - ansible_distribution == "Debian"
    fail_msg: >-
      This Docker role currently supports Debian only.
      Detected {{ ansible_distribution }}.

- name: Remove conflicting Docker packages
  ansible.builtin.apt:
    name: "{{ docker_conflicting_packages }}"
    state: absent

- name: Install Docker repository dependencies
  ansible.builtin.apt:
    name:
      - ca-certificates
      - curl
    state: present
    update_cache: true

- name: Create APT keyring directory
  ansible.builtin.file:
    path: /etc/apt/keyrings
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Download Docker repository signing key
  ansible.builtin.get_url:
    url: https://download.docker.com/linux/debian/gpg
    dest: /etc/apt/keyrings/docker.asc
    owner: root
    group: root
    mode: "0644"
    force: true

- name: Configure Docker APT repository
  ansible.builtin.template:
    src: docker.sources.j2
    dest: /etc/apt/sources.list.d/docker.sources
    owner: root
    group: root
    mode: "0644"
  register: docker_repository

- name: Update APT cache after repository change
  ansible.builtin.apt:
    update_cache: true
  when: docker_repository.changed

- name: Install Docker Engine and Compose
  ansible.builtin.apt:
    name: "{{ docker_packages }}"
    state: present
    update_cache: true

- name: Create Docker configuration directory
  ansible.builtin.file:
    path: /etc/docker
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Configure Docker log rotation
  ansible.builtin.template:
    src: daemon.json.j2
    dest: /etc/docker/daemon.json
    owner: root
    group: root
    mode: "0644"
  notify: Restart Docker

- name: Enable and start Docker
  ansible.builtin.systemd_service:
    name: docker
    state: started
    enabled: true

- name: Enable and start containerd
  ansible.builtin.systemd_service:
    name: containerd
    state: started
    enabled: true

- name: Add approved users to Docker group
  ansible.builtin.user:
    name: "{{ item }}"
    groups:
      - docker
    append: true
  loop: "{{ docker_users }}"

- name: Apply Docker configuration handlers
  ansible.builtin.meta: flush_handlers

- name: Reset SSH connection after group change
  ansible.builtin.meta: reset_connection

- name: Check Docker version
  ansible.builtin.command:
    cmd: docker --version
  register: docker_version_result
  changed_when: false

- name: Check Docker Compose version
  ansible.builtin.command:
    cmd: docker compose version
  register: docker_compose_version_result
  changed_when: false

- name: Check Docker service
  ansible.builtin.command:
    cmd: docker info
  register: docker_info_result
  changed_when: false

- name: Display Docker installation summary
  ansible.builtin.debug:
    msg:
      - "{{ docker_version_result.stdout }}"
      - "{{ docker_compose_version_result.stdout }}"
      - "Docker service is running on {{ inventory_hostname }}"
```

Docker group members can control the Docker daemon and effectively receive root-level privileges, so only trusted users should be added. ([Docker Documentation][3])

---

# Configure Portainer

## 8. Create Portainer defaults

Open:

```bash
nano roles/portainer/defaults/main.yml
```

Paste:

```yaml
---
portainer_project_directory: "/opt/portainer"
portainer_image: "portainer/portainer-ce:lts"

# Bind only to localhost. Nginx can expose it later if required.
portainer_bind_address: "127.0.0.1"
portainer_https_port: 9443
```

Binding Portainer to localhost prevents direct public access. This is useful because Docker-published ports can bypass some host firewall rules. ([Docker Documentation][1])

---

## 9. Create the Portainer Compose template

Create the template directory:

```bash
mkdir -p roles/portainer/templates
```

Open:

```bash
nano roles/portainer/templates/compose.yml.j2
```

Paste:

```yaml
---
services:
  portainer:
    image: "{{ portainer_image }}"
    container_name: portainer
    restart: always

    ports:
      - "{{ portainer_bind_address }}:{{ portainer_https_port }}:9443"

    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
    name: portainer_data
```

Portainer uses port `9443` for HTTPS and stores its persistent database in the `portainer_data` volume. Port `8000` is unnecessary unless you plan to use Edge Agents. ([Portainer Docs][4])

---

## 10. Create Portainer tasks

Open:

```bash
nano roles/portainer/tasks/main.yml
```

Replace everything with:

```yaml
---
- name: Create Portainer project directory
  ansible.builtin.file:
    path: "{{ portainer_project_directory }}"
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Install Portainer Compose file
  ansible.builtin.template:
    src: compose.yml.j2
    dest: "{{ portainer_project_directory }}/compose.yml"
    owner: root
    group: root
    mode: "0644"
  register: portainer_compose_file

- name: Deploy Portainer with Docker Compose
  community.docker.docker_compose_v2:
    project_src: "{{ portainer_project_directory }}"
    state: present

- name: Retrieve Portainer container information
  community.docker.docker_container_info:
    name: portainer
  register: portainer_container

- name: Verify Portainer container is running
  ansible.builtin.assert:
    that:
      - portainer_container.exists
      - portainer_container.container.State.Running
    fail_msg: "Portainer is not running on {{ inventory_hostname }}"

- name: Wait for Portainer HTTPS interface
  ansible.builtin.uri:
    url: "https://127.0.0.1:{{ portainer_https_port }}"
    method: GET
    validate_certs: false
    status_code:
      - 200
      - 302
      - 307
  register: portainer_web_result
  retries: 15
  delay: 5
  until: portainer_web_result.status in [200, 302, 307]

- name: Display Portainer summary
  ansible.builtin.debug:
    msg:
      - "Portainer is running on {{ inventory_hostname }}"
      - "Local URL: https://127.0.0.1:{{ portainer_https_port }}"
```

---

## 11. Create the Phase 5 playbook

Create:

```bash
nano playbooks/install-docker-portainer.yml
```

Paste:

```yaml
---
- name: Install Docker and Portainer on DevOps servers
  hosts: service_jenkins:service_sonarqube:service_nexus
  become: true
  gather_facts: true
  serial: 1

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  pre_tasks:
    - name: Wait for server connection
      ansible.builtin.wait_for_connection:
        timeout: 180

    - name: Display current target
      ansible.builtin.debug:
        msg: "Installing Docker and Portainer on {{ inventory_hostname }}"

  roles:
    - role: docker
    - role: portainer

  post_tasks:
    - name: Confirm server connection
      ansible.builtin.ping:

    - name: Display completion message
      ansible.builtin.debug:
        msg: "Docker and Portainer installation completed on {{ inventory_hostname }}"
```

---

## 12. Validate before running

```bash
yamllint roles/docker
yamllint roles/portainer
yamllint playbooks/install-docker-portainer.yml
```

Run the syntax check:

```bash
ansible-playbook \
  playbooks/install-docker-portainer.yml \
  --syntax-check
```

---

## 13. Test only Jenkins first

```bash
ansible-playbook \
  playbooks/install-docker-portainer.yml \
  --limit service_jenkins
```

Verify:

```bash
ansible service_jenkins \
  -m ansible.builtin.command \
  -a "docker --version"
```

```bash
ansible service_jenkins \
  -m ansible.builtin.command \
  -a "docker compose version"
```

```bash
ansible service_jenkins \
  -m ansible.builtin.command \
  -a "docker ps"
```

You should see the `portainer` container running.

---

## 14. Install on all three VMs

After Jenkins succeeds:

```bash
ansible-playbook playbooks/install-docker-portainer.yml
```

Expected recap:

```text
jenkins-vm   : failed=0 unreachable=0
sonarqube-vm : failed=0 unreachable=0
nexus-vm     : failed=0 unreachable=0
```

---

## 15. Final verification

```bash
ansible all \
  -m ansible.builtin.shell \
  -a 'docker --version && docker compose version && docker ps --format "{{"{{"}}.Names{{"}}"}}"'
```

Expected on every VM:

```text
Docker version ...
Docker Compose version ...
portainer
```

To access one Portainer instance securely before Nginx is configured, create an SSH tunnel:

```bash
ssh -L 9443:127.0.0.1:9443 \
  -i ~/.ssh/id_ed25519 \
  ansible@JENKINS_PUBLIC_IP
```

Then open:

```text
https://localhost:9443
```

A self-signed certificate warning is normal during this phase because Portainer creates its own certificate for port `9443`. ([Portainer Docs][4])

## Phase 5 complete checklist

```text
✓ Docker Engine installed on all three VMs
✓ Docker Compose plugin installed
✓ Buildx installed
✓ Docker starts automatically
✓ Docker log rotation configured
✓ Ansible user can execute Docker
✓ Portainer running on all three VMs
✓ Portainer data stored persistently
✓ Portainer is not publicly exposed
```

The next phase is **Phase 6 — install Jenkins natively on the Jenkins VM and install `glab`, Ansible and the required Jenkins dependencies**.

[1]: https://docs.docker.com/engine/install/debian/ "Install Docker Engine on Debian | Docker Docs"
[2]: https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_compose_v2_module.html?utm_source=chatgpt.com "community.docker.docker_compose_v2 module – Manage multi-container Docker applications with Docker Compose CLI plugin — Ansible Community Documentation"
[3]: https://docs.docker.com/engine/install/linux-postinstall?utm_source=chatgpt.com "Linux post-installation steps for Docker Engine | Docker Docs"
[4]: https://docs.portainer.io/2.33-lts/start/install-ce/server/docker/linux?utm_source=chatgpt.com "Install Portainer CE with Docker on Linux | 2.33 LTS | Portainer Documentation"
