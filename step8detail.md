# Phase 8 — Install Nexus Natively and Create Docker + Helm Repositories

This phase configures only:

```text
nexus-vm
```

Nexus will be:

* Installed directly on the VM, not in Docker.
* Run by a dedicated `nexus` Linux user.
* Managed by `systemd`.
* Available internally on `127.0.0.1:8081`.
* Configured with a Docker hosted repository on port `8082`.
* Configured with a Helm hosted repository.
* Protected with an administrator password from Ansible Vault.

The current official release is Nexus Repository `3.94.1`, and its Linux archive includes a bundled Java runtime, so you do not need to install Java separately. Sonatype recommends a dedicated non-root user, increased file limits, and approximately 8 GB RAM for a small deployment. ([Sonatype Help][1])

---

## 1. Add Nexus secrets to Ansible Vault

Open your encrypted Vault file:

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate

ansible-vault edit group_vars/vault.yml
```

Keep your existing SonarQube variables and add:

```yaml
vault_nexus_admin_password: "PUT_A_STRONG_PASSWORD_HERE"
```

Generate a password with:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(32))'
```

Save and verify:

```bash
ansible-vault view group_vars/vault.yml
```

Do not share or commit an unencrypted password.

---

## 2. Create Nexus role defaults

Open:

```bash
nano roles/nexus/defaults/main.yml
```

Replace everything with:

```yaml
---
nexus_release_version: "3.94.1"
nexus_version: "3.94.1-06"

nexus_architecture_map:
  x86_64: "x86_64"
  aarch64: "aarch64"

nexus_user: "nexus"
nexus_group: "nexus"

nexus_install_parent: "/opt"
nexus_install_directory: "/opt/nexus-{{ nexus_version }}"
nexus_symlink_directory: "/opt/sonatype/nexus"
nexus_data_directory: "/opt/sonatype-work/nexus3"

nexus_archive_name: >-
  nexus-{{ nexus_version }}-linux-{{
  nexus_architecture_map[ansible_architecture] }}.tar.gz

nexus_download_url: >-
  https://download.sonatype.com/nexus/3/{{ nexus_archive_name }}

nexus_checksum_url: >-
  https://download.sonatype.com/nexus/3/{{ nexus_archive_name }}.sha256

nexus_bind_address: "127.0.0.1"
nexus_http_port: 8081
nexus_docker_port: 8082

nexus_docker_blobstore: "docker-blob"
nexus_helm_blobstore: "helm-blob"

nexus_docker_repository: "docker-hosted"
nexus_helm_repository: "helm-hosted"
```

This pins Nexus to a known version instead of downloading an unpredictable future release. The official Linux x86-64 archive for this release is `nexus-3.94.1-06-linux-x86_64.tar.gz`. ([Sonatype Help][1])

---

## 3. Create the Nexus properties template

Create the template directory:

```bash
mkdir -p roles/nexus/templates
```

Open:

```bash
nano roles/nexus/templates/nexus.properties.j2
```

Paste:

```properties
# Managed by Ansible.

application-host={{ nexus_bind_address }}
application-port={{ nexus_http_port }}
nexus-context-path=/
```

Custom application settings belong in the data directory’s `etc/nexus.properties`, rather than modifying Nexus’s default application configuration. ([Sonatype Help][2])

---

## 4. Create `nexus.rc`

Open:

```bash
nano roles/nexus/templates/nexus.rc.j2
```

Paste:

```bash
run_as_user="{{ nexus_user }}"
```

Recent Nexus distributions may not include `nexus.rc`, so it should be created and configured with the dedicated service account. ([Sonatype Help][3])

---

## 5. Create the Nexus systemd service

Open:

```bash
nano roles/nexus/templates/nexus.service.j2
```

Paste:

```ini
[Unit]
Description=Sonatype Nexus Repository
After=network-online.target
Wants=network-online.target

[Service]
Type=forking
User={{ nexus_user }}
Group={{ nexus_group }}

LimitNOFILE=65536
TimeoutStartSec=600
TimeoutStopSec=600

ExecStart={{ nexus_symlink_directory }}/bin/nexus start
ExecStop={{ nexus_symlink_directory }}/bin/nexus stop

Restart=on-abort

[Install]
WantedBy=multi-user.target
```

Sonatype’s service guidance uses `systemd`, a dedicated `nexus` user, `Type=forking`, and an increased `LimitNOFILE`. ([Sonatype Help][3])

---

## 6. Create the Nexus handler

Open:

```bash
nano roles/nexus/handlers/main.yml
```

Paste:

```yaml
---
- name: Restart Nexus
  ansible.builtin.systemd_service:
    name: nexus
    state: restarted
    enabled: true
    daemon_reload: true
```

---

## 7. Create the Nexus role tasks

Open:

```bash
nano roles/nexus/tasks/main.yml
```

Replace everything with:

```yaml
---
- name: Validate Nexus operating system
  ansible.builtin.assert:
    that:
      - ansible_os_family == "Debian"
      - ansible_architecture in nexus_architecture_map
      - ansible_memtotal_mb | int >= 7000
    fail_msg: >-
      Nexus requires a supported Debian-family system,
      supported CPU architecture, and approximately 8 GB RAM.

- name: Validate Nexus administrator password
  ansible.builtin.assert:
    that:
      - vault_nexus_admin_password | default('') | length >= 20
    fail_msg: >-
      Define a strong vault_nexus_admin_password
      in group_vars/vault.yml.

- name: Install Nexus operating system dependencies
  ansible.builtin.apt:
    name:
      - ca-certificates
      - curl
      - gzip
      - jq
      - tar
    state: present
    update_cache: true

- name: Create Nexus group
  ansible.builtin.group:
    name: "{{ nexus_group }}"
    system: true
    state: present

- name: Create Nexus service user
  ansible.builtin.user:
    name: "{{ nexus_user }}"
    group: "{{ nexus_group }}"
    home: /opt/sonatype
    shell: /bin/bash
    system: true
    create_home: false
    state: present

- name: Create Sonatype installation directory
  ansible.builtin.file:
    path: /opt/sonatype
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Download Nexus Repository archive
  ansible.builtin.get_url:
    url: "{{ nexus_download_url }}"
    dest: "/tmp/{{ nexus_archive_name }}"
    checksum: "sha256:{{ nexus_checksum_url }}"
    owner: root
    group: root
    mode: "0644"

- name: Extract Nexus Repository archive
  ansible.builtin.unarchive:
    src: "/tmp/{{ nexus_archive_name }}"
    dest: "{{ nexus_install_parent }}"
    remote_src: true
    creates: "{{ nexus_install_directory }}/bin/nexus"
    owner: "{{ nexus_user }}"
    group: "{{ nexus_group }}"

- name: Ensure Nexus installation ownership
  ansible.builtin.file:
    path: "{{ nexus_install_directory }}"
    state: directory
    owner: "{{ nexus_user }}"
    group: "{{ nexus_group }}"
    recurse: true

- name: Create Nexus current-version symlink
  ansible.builtin.file:
    src: "{{ nexus_install_directory }}"
    dest: "{{ nexus_symlink_directory }}"
    state: link
    force: true
    owner: root
    group: root
  notify: Restart Nexus

- name: Create Nexus data configuration directory
  ansible.builtin.file:
    path: "{{ nexus_data_directory }}/etc"
    state: directory
    owner: "{{ nexus_user }}"
    group: "{{ nexus_group }}"
    mode: "0750"

- name: Ensure Nexus data-directory ownership
  ansible.builtin.file:
    path: /opt/sonatype-work
    state: directory
    owner: "{{ nexus_user }}"
    group: "{{ nexus_group }}"
    recurse: true

- name: Configure Nexus runtime properties
  ansible.builtin.template:
    src: nexus.properties.j2
    dest: "{{ nexus_data_directory }}/etc/nexus.properties"
    owner: "{{ nexus_user }}"
    group: "{{ nexus_group }}"
    mode: "0640"
  notify: Restart Nexus

- name: Configure Nexus service user
  ansible.builtin.template:
    src: nexus.rc.j2
    dest: "{{ nexus_install_directory }}/bin/nexus.rc"
    owner: "{{ nexus_user }}"
    group: "{{ nexus_group }}"
    mode: "0644"
  notify: Restart Nexus

- name: Install Nexus systemd service
  ansible.builtin.template:
    src: nexus.service.j2
    dest: /etc/systemd/system/nexus.service
    owner: root
    group: root
    mode: "0644"
  notify: Restart Nexus

- name: Enable and start Nexus
  ansible.builtin.systemd_service:
    name: nexus
    state: started
    enabled: true
    daemon_reload: true

- name: Apply pending Nexus handlers
  ansible.builtin.meta: flush_handlers

- name: Wait for Nexus HTTP port
  ansible.builtin.wait_for:
    host: "{{ nexus_bind_address }}"
    port: "{{ nexus_http_port }}"
    delay: 10
    timeout: 600
    state: started

- name: Wait until Nexus can serve requests
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/status
    method: GET
    status_code:
      - 200
      - 503
  register: nexus_status_result
  retries: 60
  delay: 10
  until: nexus_status_result.status == 200
```

The `/service/rest/v1/status` endpoint returns HTTP `200` when Nexus can serve read requests. ([Sonatype Help][4])

---

## 8. Add administrator-password automation

Continue at the bottom of:

```text
roles/nexus/tasks/main.yml
```

Paste:

```yaml
- name: Test configured Nexus administrator password
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/security/users?userId=admin
    method: GET
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    status_code:
      - 200
      - 401
  register: nexus_desired_admin_auth
  failed_when: false
  no_log: true

- name: Configure the initial Nexus administrator password
  when: nexus_desired_admin_auth.status != 200
  block:
    - name: Wait for initial Nexus administrator password file
      ansible.builtin.wait_for:
        path: "{{ nexus_data_directory }}/admin.password"
        timeout: 300
        state: present

    - name: Read initial Nexus administrator password
      ansible.builtin.slurp:
        src: "{{ nexus_data_directory }}/admin.password"
      register: nexus_initial_admin_password_file
      no_log: true

    - name: Store initial Nexus administrator password
      ansible.builtin.set_fact:
        nexus_initial_admin_password: >-
          {{
            nexus_initial_admin_password_file.content
            | b64decode
            | trim
          }}
      no_log: true

    - name: Change Nexus administrator password
      ansible.builtin.uri:
        url: >-
          http://{{ nexus_bind_address }}:{{ nexus_http_port
          }}/service/rest/v1/security/users/admin/change-password
        method: PUT
        url_username: admin
        url_password: "{{ nexus_initial_admin_password }}"
        force_basic_auth: true
        headers:
          Content-Type: text/plain
        body: "{{ vault_nexus_admin_password }}"
        status_code: 204
      no_log: true

- name: Verify final Nexus administrator credentials
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/security/users?userId=admin
    method: GET
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    status_code: 200
  no_log: true
```

Nexus creates an initial random administrator password under `$data-dir/admin.password`, and this password must be changed before normal use. ([Sonatype Help][5])

---

## 9. Disable anonymous access and enable Docker authentication

Continue in the same task file:

```yaml
- name: Disable anonymous Nexus access
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/security/anonymous
    method: PUT
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    body_format: json
    body:
      enabled: false
      userId: anonymous
      realmName: NexusAuthorizingRealm
    status_code:
      - 200
      - 204
  no_log: true

- name: Retrieve active Nexus security realms
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/security/realms/active
    method: GET
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    return_content: true
    status_code: 200
  register: nexus_active_realms
  no_log: true

- name: Enable Docker Bearer Token Realm
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/security/realms/active
    method: PUT
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    body_format: json
    body: >-
      {{
        (nexus_active_realms.json + ['DockerToken'])
        | unique
        | list
      }}
    status_code:
      - 200
      - 204
  no_log: true
```

Nexus requires the Docker Bearer Token Realm for access from Docker Engine, Podman, and other OCI-compatible clients. ([Sonatype Help][6])

---

## 10. Create the Docker and Helm blob stores

Continue:

```yaml
- name: Retrieve existing Nexus blob stores
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/blobstores
    method: GET
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    return_content: true
    status_code: 200
  register: nexus_existing_blobstores
  no_log: true

- name: Create Nexus file blob stores
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/blobstores/file
    method: POST
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    body_format: json
    body:
      name: "{{ item.name }}"
      path: "{{ item.path }}"
    status_code: 204
  loop:
    - name: "{{ nexus_docker_blobstore }}"
      path: docker
    - name: "{{ nexus_helm_blobstore }}"
      path: helm
  when:
    - item.name not in (
        nexus_existing_blobstores.json
        | map(attribute='name')
        | list
      )
  no_log: true
```

---

## 11. Create Docker and Helm hosted repositories

Continue:

```yaml
- name: Retrieve existing Nexus repositories
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/repositories
    method: GET
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    return_content: true
    status_code: 200
  register: nexus_existing_repositories
  no_log: true

- name: Create Docker hosted repository
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/repositories/docker/hosted
    method: POST
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    body_format: json
    body:
      name: "{{ nexus_docker_repository }}"
      online: true

      storage:
        blobStoreName: "{{ nexus_docker_blobstore }}"
        strictContentTypeValidation: true
        writePolicy: ALLOW

      cleanup:
        policyNames: []

      component:
        proprietaryComponents: false

      docker:
        v1Enabled: false
        forceBasicAuth: true
        httpPort: "{{ nexus_docker_port | int }}"
        httpsPort: null
        subdomain: null

    status_code: 201
  when:
    - nexus_docker_repository not in (
        nexus_existing_repositories.json
        | map(attribute='name')
        | list
      )
  no_log: true

- name: Create Helm hosted repository
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/repositories/helm/hosted
    method: POST
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    body_format: json
    body:
      name: "{{ nexus_helm_repository }}"
      online: true

      storage:
        blobStoreName: "{{ nexus_helm_blobstore }}"
        strictContentTypeValidation: true
        writePolicy: ALLOW

      cleanup:
        policyNames: []

      component:
        proprietaryComponents: false

    status_code: 201
  when:
    - nexus_helm_repository not in (
        nexus_existing_repositories.json
        | map(attribute='name')
        | list
      )
  no_log: true
```

A Docker hosted repository acts as a private registry for images. A Helm hosted repository stores internal Helm chart archives. ([Sonatype Help][7])

---

## 12. Add final verification tasks

Continue at the bottom:

```yaml
- name: Retrieve final Nexus repositories
  ansible.builtin.uri:
    url: >-
      http://{{ nexus_bind_address }}:{{ nexus_http_port
      }}/service/rest/v1/repositories
    method: GET
    url_username: admin
    url_password: "{{ vault_nexus_admin_password }}"
    force_basic_auth: true
    return_content: true
    status_code: 200
  register: nexus_final_repositories
  no_log: true

- name: Verify required Nexus repositories
  ansible.builtin.assert:
    that:
      - nexus_docker_repository in (
          nexus_final_repositories.json
          | map(attribute='name')
          | list
        )
      - nexus_helm_repository in (
          nexus_final_repositories.json
          | map(attribute='name')
          | list
        )
    fail_msg: "Required Nexus repositories were not created."

- name: Test Docker Registry API connector
  ansible.builtin.uri:
    url: "http://127.0.0.1:{{ nexus_docker_port }}/v2/"
    method: GET
    status_code:
      - 200
      - 401
  register: nexus_docker_api_result

- name: Check Nexus service status
  ansible.builtin.command:
    cmd: systemctl is-active nexus
  register: nexus_service_result
  changed_when: false

- name: Display Nexus installation summary
  ansible.builtin.debug:
    msg:
      - "Nexus service: {{ nexus_service_result.stdout }}"
      - "Nexus local URL: http://127.0.0.1:{{ nexus_http_port }}"
      - "Docker repository: {{ nexus_docker_repository }}"
      - "Docker connector: 127.0.0.1:{{ nexus_docker_port }}"
      - "Helm repository: {{ nexus_helm_repository }}"
      - "Docker blob store: {{ nexus_docker_blobstore }}"
      - "Helm blob store: {{ nexus_helm_blobstore }}"
```

A `401` response from `/v2/` is normal when the Docker registry exists but requires authentication. Docker registry login must use the registry hostname and port without adding a repository path. ([Sonatype Help][8])

---

## 13. Create the Phase 8 playbook

Open:

```bash
nano playbooks/install-nexus.yml
```

Paste:

```yaml
---
- name: Install and configure Nexus Repository
  hosts: service_nexus
  become: true
  gather_facts: true

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"
    - "{{ playbook_dir }}/../group_vars/vault.yml"

  pre_tasks:
    - name: Wait for Nexus VM connection
      ansible.builtin.wait_for_connection:
        timeout: 180

    - name: Display target server
      ansible.builtin.debug:
        msg: "Installing Nexus natively on {{ inventory_hostname }}"

  roles:
    - role: nexus

  post_tasks:
    - name: Confirm Nexus VM remains reachable
      ansible.builtin.ping:

    - name: Display completion message
      ansible.builtin.debug:
        msg: "Phase 8 completed on {{ inventory_hostname }}"
```

---

## 14. Validate before running

Run:

```bash
yamllint roles/nexus/defaults/main.yml
yamllint roles/nexus/tasks/main.yml
yamllint roles/nexus/handlers/main.yml
yamllint playbooks/install-nexus.yml
```

Syntax check:

```bash
ansible-playbook \
  playbooks/install-nexus.yml \
  --syntax-check \
  --ask-vault-pass
```

---

## 15. Install Nexus

Run:

```bash
ansible-playbook \
  playbooks/install-nexus.yml \
  --ask-vault-pass \
  -v
```

The first startup may take several minutes.

Expected recap:

```text
PLAY RECAP
nexus-vm : ok=... changed=... unreachable=0 failed=0
```

---

## 16. Verify the service

Check Nexus:

```bash
ansible service_nexus \
  --become \
  -m ansible.builtin.command \
  -a "systemctl status nexus --no-pager"
```

Check listening ports:

```bash
ansible service_nexus \
  --become \
  -m ansible.builtin.shell \
  -a "ss -lntp | grep -E ':8081|:8082'"
```

Check status API:

```bash
ansible service_nexus \
  -m ansible.builtin.uri \
  -a "url=http://127.0.0.1:8081/service/rest/v1/status status_code=200"
```

Check Docker API:

```bash
ansible service_nexus \
  --become \
  -m ansible.builtin.shell \
  -a "curl -i http://127.0.0.1:8082/v2/"
```

A `401 Unauthorized` response means the Docker connector is running and requires authentication.

---

## 17. Open Nexus through an SSH tunnel

Get the Nexus public IP:

```bash
gcloud compute instances describe nexus-vm \
  --zone=asia-southeast2-a \
  --format="get(networkInterfaces[0].accessConfigs[0].natIP)"
```

Create the tunnel:

```bash
ssh \
  -L 8081:127.0.0.1:8081 \
  -i ~/.ssh/id_ed25519 \
  ansible@NEXUS_PUBLIC_IP
```

Keep the terminal open and visit:

```text
http://localhost:8081
```

Log in with:

```text
Username: admin
Password: vault_nexus_admin_password
```

Verify these items in the Nexus interface:

```text
Repositories
├── docker-hosted
└── helm-hosted

Blob Stores
├── docker-blob
└── helm-blob
```

---

## 18. Test idempotence

Run Phase 8 again:

```bash
ansible-playbook \
  playbooks/install-nexus.yml \
  --ask-vault-pass
```

The second run should not recreate the repositories or blob stores.

Save your work:

```bash
git add .
git commit -m "Install Nexus and create Docker and Helm repositories"
```

## Phase 8 completion checklist

```text
✓ Nexus installed directly on the VM
✓ Nexus uses its bundled Java runtime
✓ Nexus runs under a dedicated nexus user
✓ Nexus runs as a systemd service
✓ Nexus starts automatically
✓ Administrator password stored in Ansible Vault
✓ Anonymous access disabled
✓ Docker Bearer Token Realm enabled
✓ Docker blob store created
✓ Helm blob store created
✓ Docker hosted repository created
✓ Helm hosted repository created
✓ Docker registry connector responds on port 8082
✓ Nexus responds on 127.0.0.1:8081
```

The next phase is **Phase 9 — install Nginx, configure the Jenkins, SonarQube and Nexus domains, and prepare HTTPS certificates**.

[1]: https://help.sonatype.com/en/download.html "Download"
[2]: https://help.sonatype.com/en/configuring-the-runtime-environment.html?utm_source=chatgpt.com "Configuring the Runtime Environment"
[3]: https://help.sonatype.com/en/run-as-a-service.html "Run as a Service"
[4]: https://help.sonatype.com/en/status-api.html "Status API"
[5]: https://help.sonatype.com/en/install-nexus-repository.html?utm_source=chatgpt.com "Install Self-Hosted Nexus Repository"
[6]: https://help.sonatype.com/en/docker-authentication.html?utm_source=chatgpt.com "Docker Authentication"
[7]: https://help.sonatype.com/en/hosted-repository-for-docker.html "Hosted Repository for Docker"
[8]: https://help.sonatype.com/en/docker-authentication.html "Docker Authentication"
