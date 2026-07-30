# Phase 7 — Deploy SonarQube and PostgreSQL

This phase configures only:

```text
sonarqube-vm
```

It will deploy:

```text
SonarQube Community Build
        ↓
PostgreSQL database
```

SonarQube will run with Docker Compose, use persistent volumes, and listen only on `127.0.0.1:9000`. Nginx and HTTPS will expose it publicly in a later phase.

A small SonarQube installation requires about 4 GB RAM and 30 GB free disk space. Your `e2-standard-2` VM with 8 GB RAM is sufficient for this student project. SonarQube also requires `vm.max_map_count ≥ 524288`, `fs.file-max ≥ 131072`, at least 131072 file descriptors and 8192 threads. ([SonarSource Docs][1])

The current Community Build supports PostgreSQL 14–18. This setup uses PostgreSQL 17. ([SonarSource Docs][2])

---

## 1. Verify the SonarQube VM

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate
```

Test connectivity:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  -m ansible.builtin.ping
```

Check Docker:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  --become \
  -m ansible.builtin.command \
  -a "docker compose version"
```

Check memory and disk:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  -m ansible.builtin.shell \
  -a "free -h && df -h /"
```

---

## 2. Create SonarQube passwords

Generate two strong passwords locally:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(32))'
python3 -c 'import secrets; print(secrets.token_urlsafe(32))'
```

Use one for PostgreSQL and one for the SonarQube administrator.

Check whether your Vault file is encrypted:

```bash
head -n 1 group_vars/vault.yml
```

When it shows:

```text
$ANSIBLE_VAULT;
```

edit it with:

```bash
ansible-vault edit group_vars/vault.yml
```

Add:

```yaml
---
vault_sonarqube_db_password: "FIRST_GENERATED_PASSWORD"
vault_sonarqube_admin_password: "SECOND_GENERATED_PASSWORD"
```

When the file is currently plain text, edit it first:

```bash
nano group_vars/vault.yml
```

Add the variables, save it, and encrypt it:

```bash
ansible-vault encrypt group_vars/vault.yml
```

Never commit an unencrypted password file.

---

## 3. Configure SonarQube role defaults

Open:

```bash
nano roles/sonarqube/defaults/main.yml
```

Replace its content with:

```yaml
---
sonarqube_project_directory: "/opt/sonarqube"

# Pinned official Community Build image
sonarqube_image: "sonarqube:26.6.0.123539-community"
sonarqube_postgres_image: "postgres:17-alpine"

sonarqube_container_name: "sonarqube"
sonarqube_postgres_container_name: "sonarqube-postgres"

sonarqube_bind_address: "127.0.0.1"
sonarqube_http_port: 9000

sonarqube_db_name: "sonar"
sonarqube_db_user: "sonar"

sonarqube_vm_max_map_count: 524288
sonarqube_fs_file_max: 131072
sonarqube_nofile_limit: 131072
sonarqube_nproc_limit: 8192

# Suitable for an 8 GB student VM
sonarqube_web_java_opts: "-Xms512m -Xmx1024m"
sonarqube_ce_java_opts: "-Xms512m -Xmx1024m"
sonarqube_search_java_opts: >-
  -Xms1024m -Xmx1024m -XX:MaxDirectMemorySize=512m
```

The official Docker image publishes the Community Build through versioned `*-community` tags as well as the mutable `community` tag. Pinning the version makes your final-project deployment reproducible. ([Docker Hub][3])

---

## 4. Create the environment template

Create the template directory:

```bash
mkdir -p roles/sonarqube/templates
```

Open:

```bash
nano roles/sonarqube/templates/sonarqube.env.j2
```

Paste:

```text
# Managed by Ansible.

POSTGRES_DB={{ sonarqube_db_name }}
POSTGRES_USER={{ sonarqube_db_user }}
POSTGRES_PASSWORD={{ vault_sonarqube_db_password }}
```

The generated remote file will use permission `0600`, so only root can read the database password.

---

## 5. Create the Docker Compose template

Open:

```bash
nano roles/sonarqube/templates/compose.yml.j2
```

Paste:

```yaml
---
name: sonarqube

services:
  postgres:
    image: "{{ sonarqube_postgres_image }}"
    container_name: "{{ sonarqube_postgres_container_name }}"
    restart: unless-stopped

    env_file:
      - .env

    volumes:
      - postgres_data:/var/lib/postgresql/data

    networks:
      - sonarqube_network

    healthcheck:
      test:
        - CMD-SHELL
        - >-
          pg_isready -U $${POSTGRES_USER}
          -d $${POSTGRES_DB}
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 20s

    shm_size: "128mb"

  sonarqube:
    image: "{{ sonarqube_image }}"
    container_name: "{{ sonarqube_container_name }}"
    restart: unless-stopped

    depends_on:
      postgres:
        condition: service_healthy

    environment:
      SONAR_JDBC_URL: >-
        jdbc:postgresql://postgres:5432/${POSTGRES_DB}
      SONAR_JDBC_USERNAME: "${POSTGRES_USER}"
      SONAR_JDBC_PASSWORD: "${POSTGRES_PASSWORD}"

      SONAR_WEB_JAVAOPTS: "{{ sonarqube_web_java_opts }}"
      SONAR_CE_JAVAOPTS: "{{ sonarqube_ce_java_opts }}"
      SONAR_SEARCH_JAVAOPTS: "{{ sonarqube_search_java_opts }}"

    env_file:
      - .env

    ports:
      - >-
        {{ sonarqube_bind_address }}:
        {{ sonarqube_http_port }}:9000

    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs

    networks:
      - sonarqube_network

    ulimits:
      nofile:
        soft: {{ sonarqube_nofile_limit }}
        hard: {{ sonarqube_nofile_limit }}
      nproc: {{ sonarqube_nproc_limit }}

networks:
  sonarqube_network:
    name: sonarqube_network

volumes:
  postgres_data:
    name: sonarqube_postgres_data

  sonarqube_data:
    name: sonarqube_data

  sonarqube_extensions:
    name: sonarqube_extensions

  sonarqube_logs:
    name: sonarqube_logs
```

SonarQube recommends environment variables for configuring a Docker installation, including `SONAR_JDBC_URL`, `SONAR_JDBC_USERNAME` and `SONAR_JDBC_PASSWORD`. ([SonarSource Docs][4])

### Important YAML correction

The `ports` section is easier and safer as one line. Replace the multiline value above with:

```yaml
    ports:
      - "{{ sonarqube_bind_address }}:{{ sonarqube_http_port }}:9000"
```

Your final `ports` section should therefore be exactly:

```yaml
    ports:
      - "{{ sonarqube_bind_address }}:{{ sonarqube_http_port }}:9000"
```

---

## 6. Create the SonarQube role tasks

Open:

```bash
nano roles/sonarqube/tasks/main.yml
```

Replace everything with:

```yaml
---
- name: Validate SonarQube variables
  ansible.builtin.assert:
    that:
      - vault_sonarqube_db_password | default('') | length >= 20
      - vault_sonarqube_admin_password | default('') | length >= 20
    fail_msg: >-
      Define strong vault_sonarqube_db_password and
      vault_sonarqube_admin_password variables in
      group_vars/vault.yml.

- name: Validate available memory
  ansible.builtin.assert:
    that:
      - ansible_memtotal_mb | int >= 3800
    fail_msg: >-
      SonarQube requires at least approximately 4 GB RAM.
      This VM reports {{ ansible_memtotal_mb }} MB.
    success_msg: >-
      SonarQube VM has {{ ansible_memtotal_mb }} MB RAM.

- name: Ensure Docker is running
  ansible.builtin.systemd_service:
    name: docker
    state: started
    enabled: true

- name: Configure maximum virtual memory maps
  ansible.posix.sysctl:
    name: vm.max_map_count
    value: "{{ sonarqube_vm_max_map_count }}"
    state: present
    sysctl_set: true
    reload: true

- name: Configure maximum host file handles
  ansible.posix.sysctl:
    name: fs.file-max
    value: "{{ sonarqube_fs_file_max }}"
    state: present
    sysctl_set: true
    reload: true

- name: Reduce swap usage
  ansible.posix.sysctl:
    name: vm.swappiness
    value: "1"
    state: present
    sysctl_set: true
    reload: true

- name: Create SonarQube project directory
  ansible.builtin.file:
    path: "{{ sonarqube_project_directory }}"
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Install SonarQube environment file
  ansible.builtin.template:
    src: sonarqube.env.j2
    dest: "{{ sonarqube_project_directory }}/.env"
    owner: root
    group: root
    mode: "0600"
  no_log: true

- name: Install SonarQube Compose file
  ansible.builtin.template:
    src: compose.yml.j2
    dest: "{{ sonarqube_project_directory }}/compose.yml"
    owner: root
    group: root
    mode: "0644"

- name: Validate Docker Compose configuration
  ansible.builtin.command:
    cmd: docker compose config --quiet
    chdir: "{{ sonarqube_project_directory }}"
  changed_when: false
  no_log: true

- name: Deploy PostgreSQL and SonarQube
  community.docker.docker_compose_v2:
    project_src: "{{ sonarqube_project_directory }}"
    state: present
    remove_orphans: true
  register: sonarqube_compose_result

- name: Wait for SonarQube system API
  ansible.builtin.uri:
    url: >-
      http://127.0.0.1:{{ sonarqube_http_port }}/api/system/status
    method: GET
    return_content: true
    status_code:
      - 200
      - 503
  register: sonarqube_system_status
  retries: 90
  delay: 10
  until:
    - sonarqube_system_status.status | default(0) == 200
    - sonarqube_system_status.json.status | default('') == 'UP'
  failed_when: false

- name: Fail when SonarQube did not become operational
  ansible.builtin.assert:
    that:
      - sonarqube_system_status.status | default(0) == 200
      - sonarqube_system_status.json.status | default('') == 'UP'
    fail_msg: >-
      SonarQube did not become operational.
      Review logs with:
      docker logs {{ sonarqube_container_name }}

- name: Test configured administrator credentials
  ansible.builtin.uri:
    url: >-
      http://127.0.0.1:{{ sonarqube_http_port
      }}/api/authentication/validate
    method: GET
    url_username: admin
    url_password: "{{ vault_sonarqube_admin_password }}"
    force_basic_auth: true
    return_content: true
    status_code:
      - 200
      - 401
  register: sonarqube_configured_auth
  failed_when: false
  no_log: true

- name: Test default administrator credentials
  ansible.builtin.uri:
    url: >-
      http://127.0.0.1:{{ sonarqube_http_port
      }}/api/authentication/validate
    method: GET
    url_username: admin
    url_password: admin
    force_basic_auth: true
    return_content: true
    status_code:
      - 200
      - 401
  register: sonarqube_default_auth
  failed_when: false
  no_log: true
  when:
    - not (
        sonarqube_configured_auth.json.valid
        | default(false)
        | bool
      )

- name: Change default SonarQube administrator password
  ansible.builtin.uri:
    url: >-
      http://127.0.0.1:{{ sonarqube_http_port
      }}/api/users/change_password
    method: POST
    url_username: admin
    url_password: admin
    force_basic_auth: true
    body_format: form-urlencoded
    body:
      login: admin
      previousPassword: admin
      password: "{{ vault_sonarqube_admin_password }}"
    status_code:
      - 204
  no_log: true
  when:
    - not (
        sonarqube_configured_auth.json.valid
        | default(false)
        | bool
      )
    - sonarqube_default_auth.json.valid
      | default(false)
      | bool

- name: Verify SonarQube administrator credentials
  ansible.builtin.uri:
    url: >-
      http://127.0.0.1:{{ sonarqube_http_port
      }}/api/authentication/validate
    method: GET
    url_username: admin
    url_password: "{{ vault_sonarqube_admin_password }}"
    force_basic_auth: true
    return_content: true
    status_code: 200
  register: sonarqube_final_auth
  no_log: true

- name: Confirm administrator authentication
  ansible.builtin.assert:
    that:
      - sonarqube_final_auth.json.valid | default(false) | bool
    fail_msg: >-
      SonarQube is running, but the configured administrator
      password could not be verified.

- name: Retrieve PostgreSQL container information
  community.docker.docker_container_info:
    name: "{{ sonarqube_postgres_container_name }}"
  register: sonarqube_postgres_info

- name: Retrieve SonarQube container information
  community.docker.docker_container_info:
    name: "{{ sonarqube_container_name }}"
  register: sonarqube_container_info

- name: Verify containers are running
  ansible.builtin.assert:
    that:
      - sonarqube_postgres_info.exists
      - sonarqube_postgres_info.container.State.Running
      - sonarqube_container_info.exists
      - sonarqube_container_info.container.State.Running
    fail_msg: "One or more SonarQube containers are not running."

- name: Display SonarQube installation summary
  ansible.builtin.debug:
    msg:
      - "SonarQube status: {{ sonarqube_system_status.json.status }}"
      - "SonarQube container: running"
      - "PostgreSQL container: running"
      - "Local URL: http://127.0.0.1:{{ sonarqube_http_port }}"
      - "Public access will be configured through Nginx and HTTPS later."
```

---

## 7. Create the Phase 7 playbook

Open:

```bash
nano playbooks/install-sonarqube.yml
```

Paste:

```yaml
---
- name: Deploy SonarQube and PostgreSQL
  hosts: service_sonarqube
  become: true
  gather_facts: true

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"
    - "{{ playbook_dir }}/../group_vars/vault.yml"

  pre_tasks:
    - name: Wait for SonarQube VM connection
      ansible.builtin.wait_for_connection:
        timeout: 180

    - name: Display target machine
      ansible.builtin.debug:
        msg: >-
          Deploying SonarQube and PostgreSQL on
          {{ inventory_hostname }}

  roles:
    - role: sonarqube

  post_tasks:
    - name: Confirm SonarQube VM remains reachable
      ansible.builtin.ping:

    - name: Display completion message
      ansible.builtin.debug:
        msg: "Phase 7 completed on {{ inventory_hostname }}"
```

---

## 8. Validate the configuration

Check YAML:

```bash
yamllint roles/sonarqube/defaults/main.yml
yamllint roles/sonarqube/tasks/main.yml
yamllint roles/sonarqube/templates/compose.yml.j2
yamllint playbooks/install-sonarqube.yml
```

Run syntax validation:

```bash
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/install-sonarqube.yml \
  --syntax-check \
  --ask-vault-pass
```

Expected:

```text
playbook: playbooks/install-sonarqube.yml
```

Run linting:

```bash
ansible-lint playbooks/install-sonarqube.yml
```

---

## 9. Deploy SonarQube

Run:

```bash
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/install-sonarqube.yml \
  --ask-vault-pass \
  -v
```

The first execution can take several minutes because the SonarQube image is approximately 1 GB compressed and the application must initialize its database and search indexes. ([Docker Hub][5])

Successful result:

```text
PLAY RECAP
sonarqube-vm : ok=... changed=... unreachable=0 failed=0
```

---

## 10. Verify the containers

List containers:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  --become \
  -m ansible.builtin.command \
  -a "docker compose -f /opt/sonarqube/compose.yml ps"
```

Expected:

```text
sonarqube            running
sonarqube-postgres   running (healthy)
```

Check SonarQube status:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  -m ansible.builtin.uri \
  -a "url=http://127.0.0.1:9000/api/system/status return_content=true"
```

Expected response includes:

```json
{
  "status": "UP"
}
```

Check the port binding:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  --become \
  -m ansible.builtin.shell \
  -a "ss -lntp | grep ':9000'"
```

Expected:

```text
127.0.0.1:9000
```

It should **not** show:

```text
0.0.0.0:9000
```

---

## 11. Open SonarQube through an SSH tunnel

Get the VM public IP:

```bash
gcloud compute instances describe sonarqube-vm \
  --zone=asia-southeast2-a \
  --format="get(networkInterfaces[0].accessConfigs[0].natIP)"
```

Create the tunnel:

```bash
ssh \
  -L 9000:127.0.0.1:9000 \
  -i ~/.ssh/id_ed25519 \
  ansible@SONARQUBE_PUBLIC_IP
```

Keep the SSH terminal open, then visit:

```text
http://localhost:9000
```

Log in with:

```text
Username: admin
Password: vault_sonarqube_admin_password
```

The role has already replaced the default `admin/admin` password.

---

## 12. Troubleshooting

### SonarQube keeps restarting

Check logs:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  --become \
  -m ansible.builtin.shell \
  -a "docker logs --tail 200 sonarqube"
```

Check PostgreSQL:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  --become \
  -m ansible.builtin.shell \
  -a "docker logs --tail 100 sonarqube-postgres"
```

### Elasticsearch bootstrap error

Check the host setting:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  -m ansible.builtin.command \
  -a "sysctl vm.max_map_count"
```

Expected:

```text
vm.max_map_count = 524288
```

### Database password changed after first deployment

Changing `vault_sonarqube_db_password` does not automatically change the password inside an existing PostgreSQL data volume.

For a fresh student environment only, reset the deployment:

```bash
ansible \
  -i inventories/gcp_compute.yml \
  service_sonarqube \
  --become \
  -m ansible.builtin.shell \
  -a "cd /opt/sonarqube && docker compose down -v"
```

Then rerun the playbook. This deletes all existing SonarQube data.

---

## 13. Test idempotence

Run Phase 7 again:

```bash
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/install-sonarqube.yml \
  --ask-vault-pass
```

Most tasks should return:

```text
ok
```

The containers should not be unnecessarily recreated.

---

## 14. Save Phase 7

```bash
git add .
git commit -m "Deploy SonarQube and PostgreSQL"
```

## Phase 7 completion checklist

```text
✓ PostgreSQL runs in Docker
✓ SonarQube Community Build runs in Docker
✓ Persistent volumes are configured
✓ Database credentials are protected with Ansible Vault
✓ Default administrator password is changed
✓ Required Linux kernel settings are configured
✓ PostgreSQL is not exposed publicly
✓ SonarQube listens only on 127.0.0.1:9000
✓ SonarQube API reports UP
✓ Both containers restart automatically
```

The next phase is **Phase 8 — install Nexus Repository natively on the Nexus VM and create Docker and Helm repositories**.

[1]: https://docs.sonarsource.com/sonarqube-community-build/server-installation/server-host-requirements?utm_source=chatgpt.com "Server host requirements | SonarQube Community Build"
[2]: https://docs.sonarsource.com/sonarqube-community-build/server-update-and-maintenance/release-notes?utm_source=chatgpt.com "Release notes | SonarQube Community Build"
[3]: https://hub.docker.com/_/sonarqube/?utm_source=chatgpt.com "sonarqube - Official Image | Docker Hub"
[4]: https://docs.sonarsource.com/sonarqube-community-build/server-installation/from-docker-image/set-up-and-start-container?utm_source=chatgpt.com "Set up and start your container | SonarQube Community ..."
[5]: https://hub.docker.com/_/sonarqube/tags?page=2&utm_source=chatgpt.com "sonarqube Tags | Docker Hub"
