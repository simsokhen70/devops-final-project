# Phase 4 — Configure All Three Servers

This phase will configure the common foundation on:

```text
jenkins-vm
sonarqube-vm
nexus-vm
```

It will:

* Update Debian packages.
* Install common administration tools.
* Set the Cambodia timezone.
* Set each machine hostname.
* Confirm the `ansible` user and SSH key.
* Install Zsh and Oh My Zsh.
* Reboot only when Debian reports that a reboot is required.
* Process one VM at a time for safety.

Ansible uses `become: true` for privilege escalation. Because your user was created through Compute Engine metadata-based SSH access, it should already have `sudo` access. ([Ansible Documentation][1])

---

## Step 1 — Open the project

Inside Ubuntu WSL:

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate
```

Commit your completed Phase 3 work first:

```bash
git add .
git commit -m "Complete Google Cloud infrastructure creation"
```

---

## Step 2 — Verify dynamic inventory

Run:

```bash
ansible-inventory \
  -i inventories/gcp_compute.yml \
  --graph
```

You should see groups similar to:

```text
@service_jenkins:
  |--jenkins-vm

@service_sonarqube:
  |--sonarqube-vm

@service_nexus:
  |--nexus-vm
```

Check the host variables for one machine:

```bash
ansible-inventory \
  -i inventories/gcp_compute.yml \
  --host jenkins-vm
```

Confirm that it shows an external IP under:

```text
ansible_host
```

---

## Step 3 — Confirm SSH connectivity

```bash
ansible \
  -i inventories/gcp_compute.yml \
  all \
  -m ping
```

Expected:

```text
jenkins-vm | SUCCESS => {
    "ping": "pong"
}

sonarqube-vm | SUCCESS => {
    "ping": "pong"
}

nexus-vm | SUCCESS => {
    "ping": "pong"
}
```

### If SSH times out

Your public internet IP may have changed.

Check your current IP:

```bash
curl -4 -s https://checkip.amazonaws.com
```

Compare it with:

```bash
grep allowed_ssh_cidr group_vars/all.yml
```

When different, update:

```yaml
allowed_ssh_cidr: "YOUR_NEW_PUBLIC_IP/32"
```

Then rerun the infrastructure playbook so it updates only the SSH firewall rule:

```bash
ansible-playbook playbooks/create-infrastructure.yml
```

---

## Step 4 — Confirm passwordless sudo

Run:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  all \
  --become \
  -m ansible.builtin.command \
  -a "whoami"
```

Expected result from every VM:

```text
root
```

Example:

```text
jenkins-vm | CHANGED | rc=0 >>
root
```

The command module reports `CHANGED` even though it is only checking the current user. That is normal for this ad-hoc test.

Do not continue until all three machines return `root`.

---

## Step 5 — Create the common-role defaults

Open:

```bash
nano roles/common/defaults/main.yml
```

Replace its content with:

```yaml
---
common_admin_user: "{{ ansible_user }}"
common_admin_home: "/home/{{ common_admin_user }}"

common_timezone: "Asia/Phnom_Penh"
common_reboot_if_required: true

common_packages:
  - apt-transport-https
  - bash-completion
  - ca-certificates
  - curl
  - dnsutils
  - git
  - gnupg
  - htop
  - jq
  - lsb-release
  - nano
  - net-tools
  - python3
  - python3-apt
  - python3-pip
  - rsync
  - sudo
  - tree
  - tzdata
  - unzip
  - vim
  - wget
  - zsh
```

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

Ansible’s `apt` module manages Debian and Ubuntu packages. The hostname module manages system hostnames, while the timezone module configures the operating-system timezone. ([Ansible Documentation][2])

---

## Step 6 — Create the common role tasks

Open:

```bash
nano roles/common/tasks/main.yml
```

Replace everything with:

```yaml
---
- name: Validate supported operating system
  ansible.builtin.assert:
    that:
      - ansible_os_family == "Debian"
    fail_msg: >-
      The common role currently supports Debian-family systems only.
      Detected: {{ ansible_distribution }} {{ ansible_distribution_version }}
    success_msg: >-
      Supported system detected:
      {{ ansible_distribution }} {{ ansible_distribution_version }}

- name: Update APT package cache
  ansible.builtin.apt:
    update_cache: true
    cache_valid_time: 3600

- name: Upgrade installed system packages
  ansible.builtin.apt:
    upgrade: dist

- name: Install common administration packages
  ansible.builtin.apt:
    name: "{{ common_packages }}"
    state: present

- name: Configure system timezone
  community.general.timezone:
    name: "{{ common_timezone }}"

- name: Configure system hostname
  ansible.builtin.hostname:
    name: "{{ inventory_hostname }}"
    use: systemd

- name: Configure hostname in /etc/hosts
  ansible.builtin.lineinfile:
    path: /etc/hosts
    regexp: '^127\.0\.1\.1\s+'
    line: "127.0.1.1 {{ inventory_hostname }}"
    state: present
    create: true
    owner: root
    group: root
    mode: "0644"

- name: Ensure administration user exists
  ansible.builtin.user:
    name: "{{ common_admin_user }}"
    groups:
      - sudo
    append: true
    create_home: true
    shell: /usr/bin/zsh
    state: present

- name: Ensure administration SSH public key is installed
  ansible.posix.authorized_key:
    user: "{{ common_admin_user }}"
    key: "{{ lookup('ansible.builtin.file', ssh_public_key_file) }}"
    state: present
    manage_dir: true
    exclusive: false

- name: Install Oh My Zsh
  ansible.builtin.git:
    repo: "https://github.com/ohmyzsh/ohmyzsh.git"
    dest: "{{ common_admin_home }}/.oh-my-zsh"
    version: master
    depth: 1
    update: false
  become: true
  become_user: "{{ common_admin_user }}"
  environment:
    HOME: "{{ common_admin_home }}"

- name: Install administration user Zsh configuration
  ansible.builtin.template:
    src: zshrc.j2
    dest: "{{ common_admin_home }}/.zshrc"
    owner: "{{ common_admin_user }}"
    group: "{{ common_admin_user }}"
    mode: "0644"

- name: Check whether a reboot is required
  ansible.builtin.stat:
    path: /var/run/reboot-required
  register: common_reboot_required

- name: Reboot server when required
  ansible.builtin.reboot:
    msg: "Reboot initiated by the Ansible common role"
    connect_timeout: 10
    reboot_timeout: 600
    pre_reboot_delay: 5
    post_reboot_delay: 15
    test_command: whoami
  when:
    - common_reboot_if_required | bool
    - common_reboot_required.stat.exists
```

The `authorized_key` task adds your existing controller public key without removing keys already managed by Google Cloud. The Ansible reboot module reboots the host and waits for it to return before continuing. ([Ansible Documentation][3])

Save and exit.

---

## Step 7 — Create the Zsh configuration template

Create the templates directory if necessary:

```bash
mkdir -p roles/common/templates
```

Open:

```bash
nano roles/common/templates/zshrc.j2
```

Paste:

```bash
# Managed by Ansible. Manual changes may be overwritten.

export ZSH="{{ common_admin_home }}/.oh-my-zsh"

ZSH_THEME="robbyrussell"

plugins=(
  git
  sudo
  history
)

source "$ZSH/oh-my-zsh.sh"

export EDITOR="vim"
export VISUAL="vim"

alias ll="ls -alF"
alias la="ls -A"
alias l="ls -CF"
alias update-system="sudo apt update && sudo apt upgrade"
alias myip="curl -4 -s https://checkip.amazonaws.com"
```

Save and exit.

Oh My Zsh’s official repository supports automated installation. Here, the role clones the official repository directly to make the operation predictable and idempotent. ([GitHub][4])

---

## Step 8 — Add a role verification task

Add this block to the bottom of:

```text
roles/common/tasks/main.yml
```

Open it:

```bash
nano roles/common/tasks/main.yml
```

Append:

```yaml
- name: Collect final hostname
  ansible.builtin.command:
    cmd: hostname
  register: common_hostname_result
  changed_when: false

- name: Collect final timezone
  ansible.builtin.command:
    cmd: timedatectl show --property=Timezone --value
  register: common_timezone_result
  changed_when: false

- name: Check Zsh installation
  ansible.builtin.command:
    cmd: zsh --version
  register: common_zsh_result
  changed_when: false

- name: Display common configuration summary
  ansible.builtin.debug:
    msg:
      - "Host: {{ common_hostname_result.stdout }}"
      - "Operating system: {{ ansible_distribution }} {{ ansible_distribution_version }}"
      - "Timezone: {{ common_timezone_result.stdout }}"
      - "Zsh: {{ common_zsh_result.stdout }}"
      - "Administration user: {{ common_admin_user }}"
```

Save and exit.

---

## Step 9 — Create the server-configuration playbook

Open:

```bash
nano playbooks/configure-servers.yml
```

Replace its content with:

```yaml
---
- name: Apply common configuration to DevOps servers
  hosts: service_jenkins:service_sonarqube:service_nexus
  become: true
  gather_facts: true

  # Configure and reboot one server at a time.
  serial: 1

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  pre_tasks:
    - name: Wait until SSH is available
      ansible.builtin.wait_for_connection:
        timeout: 180

    - name: Display target server
      ansible.builtin.debug:
        msg: "Starting common configuration on {{ inventory_hostname }}"

  roles:
    - role: common

  post_tasks:
    - name: Confirm server is reachable after configuration
      ansible.builtin.ping:

    - name: Display completion message
      ansible.builtin.debug:
        msg: "Common configuration completed on {{ inventory_hostname }}"
```

The host expression:

```yaml
hosts: service_jenkins:service_sonarqube:service_nexus
```

targets only your three labelled project machines instead of every running VM in the Google Cloud project.

Using:

```yaml
serial: 1
```

makes Ansible finish one server before starting the next one. This is safer when package upgrades might require reboots.

---

## Step 10 — Inspect the files

Run:

```bash
cat roles/common/defaults/main.yml
```

```bash
cat roles/common/tasks/main.yml
```

```bash
cat roles/common/templates/zshrc.j2
```

```bash
cat playbooks/configure-servers.yml
```

Check that no placeholder values remain.

---

## Step 11 — Validate the YAML

Run:

```bash
yamllint roles/common/defaults/main.yml
```

```bash
yamllint roles/common/tasks/main.yml
```

```bash
yamllint playbooks/configure-servers.yml
```

A warning about line length is less important than an indentation or syntax error. Fix all syntax and indentation errors.

---

## Step 12 — Run Ansible syntax checking

```bash
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/configure-servers.yml \
  --syntax-check
```

Expected:

```text
playbook: playbooks/configure-servers.yml
```

Run Ansible Lint:

```bash
ansible-lint playbooks/configure-servers.yml
```

Some style warnings may appear, but do not continue if it reports invalid YAML or an unknown module.

---

## Step 13 — Test only Jenkins first

Configure one VM before changing all three:

```bash
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/configure-servers.yml \
  --limit service_jenkins \
  --diff
```

This can take several minutes because it performs a Debian package upgrade.

If a reboot is required, output will pause while Ansible:

```text
reboots jenkins-vm
waits for SSH
reconnects
continues verification
```

Do not press `Ctrl+C` during the reboot unless the task has clearly exceeded the configured timeout.

Successful recap:

```text
PLAY RECAP
jenkins-vm : ok=... changed=... unreachable=0 failed=0
```

---

## Step 14 — Verify Jenkins VM manually

Run:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_jenkins \
  -m ansible.builtin.command \
  -a "hostname"
```

Expected:

```text
jenkins-vm
```

Check timezone:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_jenkins \
  -m ansible.builtin.command \
  -a "timedatectl show --property=Timezone --value"
```

Expected:

```text
Asia/Phnom_Penh
```

Check Zsh:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_jenkins \
  -m ansible.builtin.command \
  -a "zsh --version"
```

Check the default shell:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_jenkins \
  -m ansible.builtin.shell \
  -a "getent passwd ansible | cut -d: -f7"
```

Expected:

```text
/usr/bin/zsh
```

Check Oh My Zsh:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_jenkins \
  -m ansible.builtin.stat \
  -a "path=/home/ansible/.oh-my-zsh/oh-my-zsh.sh"
```

Look for:

```text
"exists": true
```

---

## Step 15 — Configure all three VMs

After the Jenkins-only test succeeds:

```bash
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/configure-servers.yml
```

Because Jenkins is already configured, most of its tasks should return `ok`. Ansible will then configure SonarQube and Nexus.

Expected final recap:

```text
PLAY RECAP
jenkins-vm   : ok=... changed=... unreachable=0 failed=0
sonarqube-vm : ok=... changed=... unreachable=0 failed=0
nexus-vm     : ok=... changed=... unreachable=0 failed=0
```

---

## Step 16 — Run final verification

### Connectivity

```bash
ansible \
  -i inventories/gcp_compute.yml \
  all \
  -m ping
```

### Hostnames

```bash
ansible \
  -i inventories/gcp_compute.yml \
  all \
  -m ansible.builtin.command \
  -a "hostname"
```

### Operating systems

```bash
ansible \
  -i inventories/gcp_compute.yml \
  all \
  -m ansible.builtin.command \
  -a "cat /etc/os-release"
```

### Disk space

```bash
ansible \
  -i inventories/gcp_compute.yml \
  all \
  -m ansible.builtin.command \
  -a "df -h /"
```

### Memory

```bash
ansible \
  -i inventories/gcp_compute.yml \
  all \
  -m ansible.builtin.command \
  -a "free -h"
```

### Sudo

```bash
ansible \
  -i inventories/gcp_compute.yml \
  all \
  --become \
  -m ansible.builtin.command \
  -a "whoami"
```

All machines should respond successfully.

---

## Step 17 — Test idempotence

Run the same playbook again:

```bash
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/configure-servers.yml
```

On the second run, most tasks should show:

```text
ok
```

and very few or no tasks should show:

```text
changed
```

Package repositories can occasionally cause one or two changes, but the common role should not recreate users, reinstall Oh My Zsh, or reboot unnecessarily.

---

## Step 18 — Save Phase 4

```bash
git add .
git commit -m "Add common server configuration role"
```

Check:

```bash
git status
```

Expected:

```text
nothing to commit, working tree clean
```

## Phase 4 is complete when

```text
✓ All three machines respond to Ansible
✓ Passwordless sudo works
✓ Debian packages are updated
✓ Common tools are installed
✓ Hostnames are correct
✓ Timezone is Asia/Phnom_Penh
✓ The ansible user uses Zsh
✓ Oh My Zsh is installed
✓ Reboot-required systems restarted successfully
✓ A second playbook run is mostly unchanged
```

The next phase will install **Docker Engine and Docker Compose on the three machines**, then deploy Portainer where required.

[1]: https://docs.ansible.com/projects/ansible-core/devel/playbook_guide/playbooks_privilege_escalation.html?utm_source=chatgpt.com "Understanding privilege escalation: become — Ansible Core Documentation"
[2]: https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/apt_module.html?utm_source=chatgpt.com "ansible.builtin.apt module – Manages apt-packages — Ansible Community Documentation"
[3]: https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/authorized_key_module.html?utm_source=chatgpt.com "ansible.posix.authorized_key module – Adds or removes an SSH authorized key — Ansible Community Documentation"
[4]: https://github.com/ohmyzsh/ohmyzsh?utm_source=chatgpt.com "ohmyzsh/ohmyzsh: 🙃 A delightful community- ..."
