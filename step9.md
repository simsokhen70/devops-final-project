# Phase 9 — Configure Domains, Nginx and HTTPS

This phase will provide:

```text
https://jenkins.yourdomain.com
https://sonar.yourdomain.com
https://nexus.yourdomain.com
https://registry.yourdomain.com
```

Nginx will terminate HTTPS and proxy requests to the services listening locally. Jenkins requires correct reverse-proxy headers, SonarQube relies on a reverse proxy for TLS termination, and Nexus recommends running behind a reverse proxy. ([Jenkins][1])

---

## 1. Add your domain variables

Open:

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate

nano group_vars/all.yml
```

Add:

```yaml
# Public domains
base_domain: "YOURDOMAIN.COM"

jenkins_domain: "jenkins.{{ base_domain }}"
sonarqube_domain: "sonar.{{ base_domain }}"
nexus_domain: "nexus.{{ base_domain }}"
nexus_registry_domain: "registry.{{ base_domain }}"

letsencrypt_email: "YOUR_EMAIL@example.com"
```

Replace:

```text
YOURDOMAIN.COM
YOUR_EMAIL@example.com
```

with your real information.

---

## 2. Create the DNS records

Display your static IP addresses:

```bash
gcloud compute addresses list \
  --format="table(name,address,status,region.basename())"
```

Create these **A records** in your domain provider:

| DNS record                | Points to           |
| ------------------------- | ------------------- |
| `jenkins.yourdomain.com`  | Jenkins static IP   |
| `sonar.yourdomain.com`    | SonarQube static IP |
| `nexus.yourdomain.com`    | Nexus static IP     |
| `registry.yourdomain.com` | Nexus static IP     |

For your current infrastructure, the IP mapping previously was:

```text
Jenkins:   34.128.78.239
SonarQube: 34.101.230.103
Nexus:     34.128.87.16
Registry:  34.128.87.16
```

Confirm those IPs have not changed before creating the records.

Check DNS from WSL:

```bash
dig +short jenkins.YOURDOMAIN.COM
dig +short sonar.YOURDOMAIN.COM
dig +short nexus.YOURDOMAIN.COM
dig +short registry.YOURDOMAIN.COM
```

Do not run Certbot until every domain returns the correct static IP. Certbot’s Nginx flow expects an existing HTTP site that is already reachable publicly. ([Certbot][2])

---

# Configure Nginx

## 3. Create Nginx defaults

Open:

```bash
nano roles/nginx/defaults/main.yml
```

Paste:

```yaml
---
nginx_sites: []
nginx_client_max_body_size: "0"
nginx_proxy_timeout: "3600s"
```

---

## 4. Create the WebSocket map

Create the template directory:

```bash
mkdir -p roles/nginx/templates
```

Open:

```bash
nano roles/nginx/templates/websocket-map.conf.j2
```

Paste:

```nginx
# Managed by Ansible.

map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
```

---

## 5. Create the reverse-proxy template

Open:

```bash
nano roles/nginx/templates/reverse-proxy.conf.j2
```

Paste:

```nginx
# Managed by Ansible.

server {
    listen 80;
    listen [::]:80;

    server_name {{ nginx_site.server_name }};

    access_log /var/log/nginx/{{ nginx_site.name }}.access.log;
    error_log /var/log/nginx/{{ nginx_site.name }}.error.log;

    client_max_body_size {{ nginx_client_max_body_size }};

    location / {
        proxy_pass {{ nginx_site.upstream }};
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_request_buffering off;
        proxy_buffering off;

        proxy_connect_timeout {{ nginx_proxy_timeout }};
        proxy_send_timeout {{ nginx_proxy_timeout }};
        proxy_read_timeout {{ nginx_proxy_timeout }};
    }
}
```

Nginx uses `proxy_pass` to forward requests and `proxy_set_header` to control the headers passed to the upstream application. Jenkins specifically recommends disabling request buffering for HTTP CLI operations and warns not to add a trailing slash to its `proxy_pass` target. ([Nginx][3])

---

## 6. Create the Nginx handler

Open:

```bash
nano roles/nginx/handlers/main.yml
```

Paste:

```yaml
---
- name: Reload Nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: reloaded
    enabled: true
```

---

## 7. Create the Nginx tasks

Open:

```bash
nano roles/nginx/tasks/main.yml
```

Paste:

```yaml
---
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true

- name: Enable and start Nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: started
    enabled: true

- name: Remove the default Nginx site
  ansible.builtin.file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  notify: Reload Nginx

- name: Install WebSocket connection map
  ansible.builtin.template:
    src: websocket-map.conf.j2
    dest: /etc/nginx/conf.d/websocket-map.conf
    owner: root
    group: root
    mode: "0644"
  notify: Reload Nginx

- name: Install reverse-proxy site configurations
  ansible.builtin.template:
    src: reverse-proxy.conf.j2
    dest: "/etc/nginx/sites-available/{{ nginx_site.name }}.conf"
    owner: root
    group: root
    mode: "0644"
  loop: "{{ nginx_sites }}"
  loop_control:
    loop_var: nginx_site
    label: "{{ nginx_site.server_name }}"
  notify: Reload Nginx

- name: Enable reverse-proxy sites
  ansible.builtin.file:
    src: "/etc/nginx/sites-available/{{ nginx_site.name }}.conf"
    dest: "/etc/nginx/sites-enabled/{{ nginx_site.name }}.conf"
    state: link
    force: true
  loop: "{{ nginx_sites }}"
  loop_control:
    loop_var: nginx_site
    label: "{{ nginx_site.server_name }}"
  notify: Reload Nginx

- name: Validate Nginx configuration
  ansible.builtin.command:
    cmd: nginx -t
  changed_when: false

- name: Apply Nginx configuration
  ansible.builtin.meta: flush_handlers

- name: Confirm Nginx is active
  ansible.builtin.command:
    cmd: systemctl is-active nginx
  register: nginx_service_status
  changed_when: false

- name: Display Nginx status
  ansible.builtin.debug:
    msg:
      - "Nginx: {{ nginx_service_status.stdout }}"
      - "Configured domains: {{ nginx_sites | map(attribute='server_name') | list }}"
```

---

## 8. Create the Nginx playbook

Open:

```bash
nano playbooks/configure-nginx.yml
```

Paste:

```yaml
---
- name: Configure Jenkins Nginx reverse proxy
  hosts: service_jenkins
  become: true
  gather_facts: true

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  roles:
    - role: nginx
      vars:
        nginx_sites:
          - name: jenkins
            server_name: "{{ jenkins_domain }}"
            upstream: "http://127.0.0.1:8080"

- name: Configure SonarQube Nginx reverse proxy
  hosts: service_sonarqube
  become: true
  gather_facts: true

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  roles:
    - role: nginx
      vars:
        nginx_sites:
          - name: sonarqube
            server_name: "{{ sonarqube_domain }}"
            upstream: "http://127.0.0.1:9000"

- name: Configure Nexus Nginx reverse proxies
  hosts: service_nexus
  become: true
  gather_facts: true

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  roles:
    - role: nginx
      vars:
        nginx_sites:
          - name: nexus
            server_name: "{{ nexus_domain }}"
            upstream: "http://127.0.0.1:8081"

          - name: nexus-registry
            server_name: "{{ nexus_registry_domain }}"
            upstream: "http://127.0.0.1:8082"
```

---

## 9. Validate and run Nginx configuration

```bash
yamllint roles/nginx
yamllint playbooks/configure-nginx.yml
```

```bash
ansible-playbook \
  playbooks/configure-nginx.yml \
  --syntax-check
```

Run:

```bash
ansible-playbook \
  playbooks/configure-nginx.yml \
  -v
```

Expected:

```text
jenkins-vm   : failed=0
sonarqube-vm : failed=0
nexus-vm     : failed=0
```

---

## 10. Test HTTP before HTTPS

From WSL:

```bash
curl -I http://jenkins.YOURDOMAIN.COM
curl -I http://sonar.YOURDOMAIN.COM
curl -I http://nexus.YOURDOMAIN.COM
```

Test the Docker registry:

```bash
curl -i http://registry.YOURDOMAIN.COM/v2/
```

For the registry, `401` or `403` is acceptable because anonymous Nexus access is disabled. The presence of the `Docker-Distribution-Api-Version: registry/2.0` response header confirms that the Docker endpoint is responding.

Do not proceed until the domains respond through HTTP.

---

# Configure HTTPS

## 11. Create Certbot defaults

Open:

```bash
nano roles/certbot/defaults/main.yml
```

Paste:

```yaml
---
certbot_domains: []
certbot_email: ""
```

---

## 12. Create the Certbot tasks

Open:

```bash
nano roles/certbot/tasks/main.yml
```

Paste:

```yaml
---
- name: Validate Certbot variables
  ansible.builtin.assert:
    that:
      - certbot_email | length > 5
      - "'@' in certbot_email"
      - certbot_domains | length > 0
      - "'YOURDOMAIN' not in certbot_email"
    fail_msg: >-
      Configure letsencrypt_email and the public domains
      before requesting HTTPS certificates.

- name: Install Certbot and Nginx integration
  ansible.builtin.apt:
    name:
      - certbot
      - python3-certbot-nginx
    state: present
    update_cache: true

- name: Request HTTPS certificates
  ansible.builtin.command:
    argv:
      - certbot
      - --nginx
      - --non-interactive
      - --agree-tos
      - --redirect
      - --email
      - "{{ certbot_email }}"
      - --cert-name
      - "{{ certbot_domain }}"
      - -d
      - "{{ certbot_domain }}"
    creates: "/etc/letsencrypt/live/{{ certbot_domain }}/fullchain.pem"
  loop: "{{ certbot_domains }}"
  loop_control:
    loop_var: certbot_domain
    label: "{{ certbot_domain }}"

- name: Enable Certbot renewal timer
  ansible.builtin.systemd_service:
    name: certbot.timer
    state: started
    enabled: true

- name: Validate final Nginx configuration
  ansible.builtin.command:
    cmd: nginx -t
  changed_when: false

- name: Reload Nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: reloaded

- name: Display certificate summary
  ansible.builtin.debug:
    msg:
      - "HTTPS certificates configured."
      - "Domains: {{ certbot_domains }}"
```

Certbot’s Nginx integration can obtain the certificate and edit the Nginx configuration to serve HTTPS automatically. ([Certbot][4])

---

## 13. Create the HTTPS playbook

Open:

```bash
nano playbooks/configure-https.yml
```

Paste:

```yaml
---
- name: Configure Jenkins HTTPS certificate
  hosts: service_jenkins
  become: true
  gather_facts: false

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  roles:
    - role: certbot
      vars:
        certbot_email: "{{ letsencrypt_email }}"
        certbot_domains:
          - "{{ jenkins_domain }}"

- name: Configure SonarQube HTTPS certificate
  hosts: service_sonarqube
  become: true
  gather_facts: false

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  roles:
    - role: certbot
      vars:
        certbot_email: "{{ letsencrypt_email }}"
        certbot_domains:
          - "{{ sonarqube_domain }}"

- name: Configure Nexus HTTPS certificates
  hosts: service_nexus
  become: true
  gather_facts: false

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  roles:
    - role: certbot
      vars:
        certbot_email: "{{ letsencrypt_email }}"
        certbot_domains:
          - "{{ nexus_domain }}"
          - "{{ nexus_registry_domain }}"
```

---

## 14. Validate and configure HTTPS

```bash
yamllint roles/certbot
yamllint playbooks/configure-https.yml
```

```bash
ansible-playbook \
  playbooks/configure-https.yml \
  --syntax-check
```

Run:

```bash
ansible-playbook \
  playbooks/configure-https.yml \
  -v
```

Expected recap:

```text
jenkins-vm   : failed=0
sonarqube-vm : failed=0
nexus-vm     : failed=0
```

---

## 15. Verify HTTPS

```bash
curl -I https://jenkins.YOURDOMAIN.COM
curl -I https://sonar.YOURDOMAIN.COM
curl -I https://nexus.YOURDOMAIN.COM
```

Test the registry:

```bash
curl -i https://registry.YOURDOMAIN.COM/v2/
```

Expected registry result:

```text
HTTP/2 401
```

or:

```text
HTTP/2 403
Docker-Distribution-Api-Version: registry/2.0
```

Confirm HTTP redirects to HTTPS:

```bash
curl -I http://jenkins.YOURDOMAIN.COM
```

Expected:

```text
301 Moved Permanently
Location: https://jenkins.YOURDOMAIN.COM/
```

---

## 16. Test certificate renewal

```bash
ansible all \
  --become \
  -m ansible.builtin.command \
  -a "systemctl is-enabled certbot.timer"
```

Every VM should return:

```text
enabled
```

Test renewal:

```bash
ansible all \
  --become \
  -m ansible.builtin.command \
  -a "certbot renew --dry-run"
```

---

## 17. Save Phase 9

```bash
git add .
git commit -m "Configure service domains and HTTPS"
```

## Phase 9 is complete when

```text
✓ Jenkins works through its HTTPS domain
✓ SonarQube works through its HTTPS domain
✓ Nexus works through its HTTPS domain
✓ Nexus Docker registry works through HTTPS
✓ HTTP redirects to HTTPS
✓ Nginx proxies only to local application ports
✓ Certificates are trusted
✓ Certbot automatic renewal is enabled
```

After HTTPS works, Jenkins’ configured public URL should eventually be set to the same HTTPS address; Jenkins documentation notes that the configured Jenkins URL should match the URL used through the reverse proxy. ([Jenkins][5])

[1]: https://www.jenkins.io/doc/book/system-administration/reverse-proxy-configuration-with-jenkins/?utm_source=chatgpt.com "Reverse proxy configuration"
[2]: https://certbot.eff.org/instructions?os=osx&tab=wildcard&ws=nginx&utm_source=chatgpt.com "Certbot Instructions | Certbot"
[3]: https://nginx.org/en/docs/http/ngx_http_proxy_module.html?utm_source=chatgpt.com "Module ngx_http_proxy_module"
[4]: https://certbot.eff.org/instructions?os=pip&ws=nginx&utm_source=chatgpt.com "Nginx on Linux (pip) - Certbot Instructions | Certbot"
[5]: https://www.jenkins.io/doc/book/system-administration/reverse-proxy-configuration-troubleshooting/?utm_source=chatgpt.com "Reverse proxy - Issues"
