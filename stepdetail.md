# DevOps Final Project To-Do List

**Google Cloud Compute Engine + Ansible + Jenkins + SonarQube + Nexus**

## 1. Confirm the architecture

Your diagram and written requirement conflict slightly:

* The diagram says Jenkins runs in a container.
* The written requirement says **Jenkins and Nexus must be installed directly on the machine**.

For the final project, follow the written requirement:

| Machine        | Installation                                               |
| -------------- | ---------------------------------------------------------- |
| `jenkins-vm`   | Jenkins installed natively as a `systemd` service          |
| `sonarqube-vm` | SonarQube and PostgreSQL using Docker Compose              |
| `nexus-vm`     | Nexus Repository installed natively as a `systemd` service |

Install Docker, Docker Compose, Portainer and Oh My Zsh according to the diagram. Jenkins’ official Debian/Ubuntu package creates a `jenkins` user, runs Jenkins as a service and listens on port `8080` by default. ([Jenkins][1])

Suggested domains:

```text
jenkins.yourdomain.com
sonar.yourdomain.com
nexus.yourdomain.com
registry.yourdomain.com     # Nexus Docker repository
```

---

# Phase 1 — Prepare Google Cloud

## 2. Create the GCP project

* [ ] Create a Google Cloud project.
* [ ] Enable billing.
* [ ] Enable the Compute Engine API.
* [ ] Select one region and zone.
* [ ] Create a dedicated service account for Ansible.
* [ ] Assign only the permissions required to manage:

  * Compute instances
  * VPC network and subnet
  * Firewall rules
  * External IP addresses
  * Cloud DNS records, when using Cloud DNS
* [ ] Create credentials for your local Ansible control machine.
* [ ] Never commit the service-account credential file to Git.
* [ ] Purchase or prepare a domain name.
* [ ] Decide whether DNS will be managed by Google Cloud DNS or another provider.

## 3. Plan the GCP resources

Create the following resources through Ansible:

* [ ] One custom VPC network.
* [ ] One subnet.
* [ ] Three VM instances.
* [ ] Three static external IP addresses.
* [ ] Firewall rule for SSH.
* [ ] Firewall rule for HTTP.
* [ ] Firewall rule for HTTPS.
* [ ] Internal communication between the three machines.
* [ ] Optional persistent data disks for Jenkins and Nexus.

Use restrictive firewall rules:

```text
22/tcp   → only your public IP
80/tcp   → internet, required for HTTP and certificate validation
443/tcp  → internet
```

Do not publicly expose Jenkins `8080`, SonarQube `9000` or Nexus `8081`. Nginx should be the public entry point. Google recommends least-privilege firewall rules that allow only the protocols and ports required. ([Google Cloud Documentation][2])

Reserve static external IP addresses before creating DNS records. Remember that an unassigned reserved IP can continue generating charges, so your destroy playbook should remove it. ([Google Cloud Documentation][3])

---

# Phase 2 — Create the Ansible project

## 4. Prepare your local control machine

* [ ] Install Python.
* [ ] Install Ansible.
* [ ] Install Google authentication libraries.
* [ ] Install the Google Cloud Ansible collection.
* [ ] Install `ansible-lint`.
* [ ] Install `yamllint`.
* [ ] Configure your SSH public/private key.
* [ ] Test authentication to Google Cloud.

Example collection file:

```yaml
# requirements.yml
collections:
  - name: google.cloud
  - name: community.general
  - name: community.docker
  - name: ansible.posix
```

Install it with:

```bash
ansible-galaxy collection install -r requirements.yml
```

Use `google.cloud.gcp_compute_instance` for creating and deleting Compute Engine instances. Use the `google.cloud.gcp_compute` inventory plugin to automatically discover the created machines. ([Ansible Documentation][4])

## 5. Recommended repository structure

```text
devops-final-project/
├── ansible.cfg
├── requirements.yml
├── README.md
├── .gitignore
│
├── inventories/
│   └── gcp_compute.yml
│
├── group_vars/
│   ├── all.yml
│   └── vault.yml
│
├── playbooks/
│   ├── create-infrastructure.yml
│   ├── configure-servers.yml
│   ├── configure-dns.yml
│   ├── configure-https.yml
│   ├── verify.yml
│   ├── backup.yml
│   └── destroy-infrastructure.yml
│
├── roles/
│   ├── gcp_infrastructure/
│   ├── common/
│   ├── docker/
│   ├── portainer/
│   ├── ohmyzsh/
│   ├── jenkins/
│   ├── sonarqube/
│   ├── nexus/
│   ├── nexus_repositories/
│   ├── nginx/
│   ├── certbot/
│   └── verification/
│
├── templates/
├── files/
└── Jenkinsfile
```

---

# Phase 3 — Infrastructure creation playbook

## 6. Build `create-infrastructure.yml`

The playbook should run locally and create:

* [ ] VPC network.
* [ ] Subnet.
* [ ] Firewall rules.
* [ ] Static IP addresses.
* [ ] Jenkins VM.
* [ ] SonarQube VM.
* [ ] Nexus VM.
* [ ] Boot disks and optional data disks.
* [ ] VM network tags.
* [ ] SSH metadata or OS Login configuration.
* [ ] Labels such as:

```yaml
environment: final-project
managed_by: ansible
service: jenkins
```

Make these configurable variables:

```yaml
gcp_project_id:
gcp_region:
gcp_zone:
gcp_machine_type:
gcp_image_project:
gcp_image_family:
jenkins_disk_size:
sonarqube_disk_size:
nexus_disk_size:
domain_name:
admin_email:
allowed_ssh_cidr:
```

## 7. Configure dynamic inventory

Create an inventory such as:

```text
inventories/gcp_compute.yml
```

Automatically group hosts using labels or instance names:

```text
jenkins
sonarqube
nexus
devops_servers
```

Test it:

```bash
ansible-inventory -i inventories/gcp_compute.yml --graph
```

Then test connectivity:

```bash
ansible -i inventories/gcp_compute.yml all -m ping
```

---

# Phase 4 — Common server configuration

## 8. Create the `common` role

Apply this role to all three machines:

* [ ] Update the operating system packages.
* [ ] Set hostname.
* [ ] Set timezone.
* [ ] Install common tools:

  * `curl`
  * `wget`
  * `git`
  * `unzip`
  * `jq`
  * `vim`
  * `htop`
  * `ca-certificates`
  * `gnupg`
* [ ] Create an administration user.
* [ ] Add SSH public key.
* [ ] Disable password-based SSH authentication.
* [ ] Configure UFW or host firewall.
* [ ] Install Oh My Zsh.
* [ ] Configure log rotation.
* [ ] Enable automatic service startup.
* [ ] Configure time synchronization.
* [ ] Set useful server limits.

Ensure the role is **idempotent**: running it twice should not repeatedly change the server.

---

# Phase 5 — Docker and Portainer

## 9. Create the `docker` role

Install Docker from its official repository:

* [ ] Docker Engine.
* [ ] Docker CLI.
* [ ] Containerd.
* [ ] Docker Buildx plugin.
* [ ] Docker Compose plugin.
* [ ] Enable and start Docker.
* [ ] Configure Docker log rotation.
* [ ] Add approved users to the Docker group.

Docker currently distributes Compose through the `docker-compose-plugin`, which provides the `docker compose` command. ([Docker Documentation][5])

Be careful: membership in the Docker group effectively grants root-level privileges. Document this clearly in your README, especially because the Jenkins user will need Docker access. ([Docker Documentation][6])

## 10. Create the `portainer` role

* [ ] Create a persistent Portainer volume.
* [ ] Run Portainer with Docker Compose.
* [ ] Set restart policy.
* [ ] Do not expose Portainer publicly unless required.
* [ ] Restrict access using firewall rules or an HTTPS reverse proxy.
* [ ] Store the Compose file under `/opt/portainer/compose.yml`.

---

# Phase 6 — Jenkins machine

## 11. Install Jenkins natively

On `jenkins-vm`:

* [ ] Install a Java version supported by the chosen Jenkins LTS release.
* [ ] Add the official Jenkins package repository.
* [ ] Install Jenkins through the OS package.
* [ ] Enable and start the Jenkins service.
* [ ] Confirm it listens only on port `8080`.
* [ ] Save Jenkins data under `/var/lib/jenkins`.
* [ ] Install Nginx.
* [ ] Configure Nginx to proxy HTTPS traffic to `127.0.0.1:8080`.
* [ ] Retrieve or automate the initial administrator password.
* [ ] Install required Jenkins plugins.

## 12. Install Jenkins command-line dependencies

Jenkins jobs must be able to execute:

```text
docker
docker compose
glab
ansible
git
ssh
```

Complete these tasks:

* [ ] Install Docker and Compose system-wide.
* [ ] Install Ansible system-wide.
* [ ] Install GitLab CLI, `glab`.
* [ ] Add the `jenkins` user to the Docker group.
* [ ] Add required SSH known-host entries.
* [ ] Create `/var/lib/jenkins/.ssh`.
* [ ] Configure GitLab credentials through Jenkins Credentials.
* [ ] Configure Nexus credentials through Jenkins Credentials.
* [ ] Configure SonarQube token through Jenkins Credentials.
* [ ] Restart Jenkins after group-membership changes.

Verify:

```bash
sudo -u jenkins docker version
sudo -u jenkins docker compose version
sudo -u jenkins glab --version
sudo -u jenkins ansible --version
```

## 13. Configure Jenkins

* [ ] Create the administrator account.
* [ ] Disable anonymous administration.
* [ ] Install plugins such as:

  * Git
  * GitLab
  * Pipeline
  * Credentials Binding
  * Docker Pipeline
  * SonarQube Scanner
  * SSH Agent
* [ ] Configure the SonarQube server.
* [ ] Configure the Nexus registry.
* [ ] Create a sample Pipeline job.
* [ ] Add a `Jenkinsfile` to your source repository.

---

# Phase 7 — SonarQube machine

## 14. Prepare the SonarQube host

On `sonarqube-vm`:

* [ ] Install Docker and Docker Compose.
* [ ] Configure the required Linux kernel limits.
* [ ] Configure file-descriptor limits.
* [ ] Configure persistent volumes.
* [ ] Install Nginx.
* [ ] Install Portainer.

SonarQube uses embedded Elasticsearch and requires host-level Linux settings such as an adequate `vm.max_map_count`, file descriptors and thread limits, even when SonarQube is running inside Docker. ([SonarSource Documentation][7])

## 15. Deploy SonarQube

Use Docker Compose for:

* [ ] SonarQube Community Build.
* [ ] PostgreSQL, when required by your selected version and architecture.
* [ ] Persistent SonarQube data.
* [ ] Persistent extensions.
* [ ] Persistent logs.
* [ ] Persistent PostgreSQL data.
* [ ] Docker health checks.
* [ ] Restart policies.

SonarQube officially supports starting the Community Build through Docker or Docker Compose. ([SonarSource Documentation][8])

Place the files here:

```text
/opt/sonarqube/
├── compose.yml
└── .env
```

Do not store database passwords directly in Git.

## 16. Configure SonarQube

* [ ] Change the default administrator password.
* [ ] Create a Jenkins project.
* [ ] Generate a SonarQube token for Jenkins.
* [ ] Configure a webhook back to Jenkins.
* [ ] Configure a quality gate.
* [ ] Test a source-code scan.
* [ ] Configure Nginx to proxy to `127.0.0.1:9000`.

---

# Phase 8 — Nexus machine

## 17. Install Nexus directly on the VM

On `nexus-vm`:

* [ ] Create a dedicated `nexus` system user.
* [ ] Download the Nexus distribution.
* [ ] Extract it under `/opt/nexus`.
* [ ] Store persistent data under `/opt/sonatype-work` or a dedicated mounted disk.
* [ ] Correct directory ownership.
* [ ] Configure JVM memory.
* [ ] Configure file-descriptor limits.
* [ ] Create a `systemd` service.
* [ ] Enable and start Nexus.
* [ ] Configure Nexus to listen only on its internal application port.
* [ ] Install Nginx.
* [ ] Proxy `nexus.yourdomain.com` to Nexus.

Sonatype supports Nexus as a standalone application on a self-hosted machine. Nexus also requires attention to file handles and persistent storage. ([Sonatype Help][9])

## 18. Automate Nexus setup

Do not configure everything manually in the UI. Use Ansible’s `uri` module against the Nexus REST API.

* [ ] Wait until Nexus API becomes available.
* [ ] Retrieve the initial administrator password.
* [ ] Change the administrator password.
* [ ] Disable anonymous access unless required.
* [ ] Create a Jenkins deployment user.
* [ ] Create a Docker blob store named `docker-blob`.
* [ ] Create a Helm blob store named `helm-blob`.
* [ ] Create a Docker hosted repository.
* [ ] Create a Helm hosted repository.
* [ ] Optionally create Docker and Helm proxy repositories.
* [ ] Optionally create Docker and Helm group repositories.
* [ ] Set cleanup policies.
* [ ] Configure blob-store quotas.
* [ ] Configure a Docker registry connector on an internal port.
* [ ] Proxy that connector through `registry.yourdomain.com:443`.

Nexus hosted Docker repositories use a selected blob store, while Nexus Helm repositories support hosted, proxy and group configurations. ([Sonatype Help][10])

---

# Phase 9 — DNS and HTTPS

## 19. Create DNS records

After the static IP addresses exist:

```text
jenkins.yourdomain.com  → Jenkins static IP
sonar.yourdomain.com    → SonarQube static IP
nexus.yourdomain.com    → Nexus static IP
registry.yourdomain.com → Nexus static IP
```

* [ ] Automate records through Cloud DNS when possible.
* [ ] Otherwise document the manual DNS steps.
* [ ] Wait for DNS resolution before running Certbot.
* [ ] Verify with `dig` or `nslookup`.

## 20. Configure Nginx

Create one Nginx template for each service:

```text
jenkins → 127.0.0.1:8080
sonar   → 127.0.0.1:9000
nexus   → 127.0.0.1:8081
registry → Nexus Docker connector
```

Each configuration should include:

* [ ] Correct proxy headers.
* [ ] WebSocket support where required.
* [ ] Upload-size limits for Nexus.
* [ ] Proxy timeouts.
* [ ] HTTP-to-HTTPS redirect.
* [ ] Access and error logs.
* [ ] Nginx configuration validation before reload.

## 21. Issue HTTPS certificates

* [ ] Install Certbot.
* [ ] Install the Certbot Nginx plugin.
* [ ] Request a certificate for every domain.
* [ ] Configure HTTP-to-HTTPS redirection.
* [ ] Enable automatic renewal.
* [ ] Test certificate renewal.
* [ ] Add an Ansible handler to reload Nginx.

Certbot can obtain a certificate and modify an Nginx configuration automatically using `certbot --nginx`. ([Certbot][11])

Verify:

```bash
curl -I https://jenkins.yourdomain.com
curl -I https://sonar.yourdomain.com
curl -I https://nexus.yourdomain.com
curl -I https://registry.yourdomain.com/v2/
```

---

# Phase 10 — Destroy/reset playbook

## 22. Create `destroy-infrastructure.yml`

The destroy playbook should execute on localhost.

Add a safety confirmation:

```bash
ansible-playbook playbooks/destroy-infrastructure.yml \
  -e confirm_destroy=true
```

The playbook should:

* [ ] Fail unless `confirm_destroy=true`.
* [ ] Optionally create Jenkins and Nexus backups.
* [ ] Delete DNS records.
* [ ] Delete VM instances.
* [ ] Delete attached data disks when full reset is requested.
* [ ] Release static external IP addresses.
* [ ] Delete firewall rules.
* [ ] Delete the subnet.
* [ ] Delete the VPC network.
* [ ] Confirm that no project resources remain.
* [ ] Print a destruction summary.

Support two destruction modes:

```text
reset_mode=compute
```

Deletes VMs but preserves data disks and DNS.

```text
reset_mode=full
```

Deletes VMs, disks, IPs, DNS, firewall rules, subnet and VPC.

Use `state: absent` with the same Ansible modules used for creation.

---

# Phase 11 — Verification playbook

## 23. Create `verify.yml`

Automate these checks:

### Infrastructure

* [ ] Three VMs exist.
* [ ] All machines answer SSH.
* [ ] Static IP addresses are assigned.
* [ ] Only intended firewall ports are exposed.

### Jenkins

* [ ] Jenkins service is active.
* [ ] Port `8080` is listening locally.
* [ ] HTTPS domain returns a successful response.
* [ ] Jenkins user can run Docker.
* [ ] Jenkins user can run Docker Compose.
* [ ] Jenkins user can run `glab`.
* [ ] Jenkins user can run Ansible.

### SonarQube

* [ ] SonarQube container is healthy.
* [ ] Database container is healthy.
* [ ] SonarQube API reports an operational state.
* [ ] HTTPS domain is working.

### Nexus

* [ ] Nexus service is active.
* [ ] Nexus API is responding.
* [ ] Docker repository exists.
* [ ] Helm repository exists.
* [ ] Both blob stores exist.
* [ ] HTTPS domain is working.

### TLS

* [ ] All certificates are trusted.
* [ ] Certificates match the domains.
* [ ] HTTP redirects to HTTPS.
* [ ] Renewal timer exists.

---

# Phase 12 — Build the final CI/CD demonstration

## 24. Create a complete Jenkins Pipeline

Your final demo pipeline should:

1. Clone source code from GitLab.
2. Run unit tests.
3. Run SonarQube analysis.
4. Wait for the quality gate.
5. Build a Docker image.
6. Log in to the Nexus Docker registry.
7. Push the image to Nexus.
8. Optionally package a Helm chart.
9. Upload the Helm chart to Nexus.
10. Optionally deploy the application using Ansible.

Example flow:

```text
GitLab
   ↓
Jenkins checkout
   ↓
Unit tests
   ↓
SonarQube analysis
   ↓
Quality Gate
   ↓
Docker build
   ↓
Push image to Nexus
   ↓
Upload Helm package
```

---

# Phase 13 — Testing and documentation

## 25. Run quality checks

* [ ] Run `yamllint`.
* [ ] Run `ansible-lint`.
* [ ] Run Ansible syntax checks.
* [ ] Run the infrastructure playbook from an empty project.
* [ ] Run the configuration playbook twice.
* [ ] Confirm the second execution is idempotent.
* [ ] Destroy everything.
* [ ] Recreate everything.
* [ ] Verify the complete environment again.

Commands:

```bash
yamllint .
ansible-lint
ansible-playbook playbooks/create-infrastructure.yml --syntax-check
ansible-playbook -i inventories/gcp_compute.yml \
  playbooks/configure-servers.yml --syntax-check
```

## 26. Complete the README

Your README should include:

* [ ] Project objective.
* [ ] Architecture diagram.
* [ ] GCP prerequisites.
* [ ] Domain requirements.
* [ ] Repository structure.
* [ ] Required Ansible collections.
* [ ] Secret-management instructions.
* [ ] Infrastructure creation command.
* [ ] Configuration command.
* [ ] Verification command.
* [ ] Destruction command.
* [ ] Service URLs.
* [ ] Jenkins pipeline flow.
* [ ] Nexus repository names.
* [ ] Backup and recovery information.
* [ ] Security decisions.
* [ ] Known limitations.
* [ ] Screenshots of all working services.

## 27. Protect sensitive files

Add these to `.gitignore`:

```gitignore
*.json
*.pem
*.key
.env
vault-password*
credentials/
artifacts/
*.retry
```

Store secrets in Ansible Vault:

```bash
ansible-vault create group_vars/vault.yml
```

Include:

```text
Nexus administrator password
Jenkins administrator password
SonarQube token
GitLab token
DNS provider token
Database password
Nexus deployment credentials
```

---

# Recommended execution order

```bash
# 1. Install collections
ansible-galaxy collection install -r requirements.yml

# 2. Create GCP resources
ansible-playbook playbooks/create-infrastructure.yml

# 3. Check inventory
ansible-inventory -i inventories/gcp_compute.yml --graph

# 4. Configure all machines
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/configure-servers.yml \
  --ask-vault-pass

# 5. Configure DNS
ansible-playbook playbooks/configure-dns.yml --ask-vault-pass

# 6. Configure HTTPS after DNS resolves
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/configure-https.yml

# 7. Verify everything
ansible-playbook \
  -i inventories/gcp_compute.yml \
  playbooks/verify.yml

# 8. Destroy the infrastructure
ansible-playbook \
  playbooks/destroy-infrastructure.yml \
  -e confirm_destroy=true \
  -e reset_mode=full
```

## Final definition of done

Your project is finished when one command can create the infrastructure, one command can configure every service, all domains work through trusted HTTPS, Jenkins can run Docker/Compose/Ansible/`glab`, Nexus contains working Docker and Helm repositories, a sample Jenkins pipeline passes through SonarQube and pushes an artifact to Nexus, and the destroy playbook removes all selected GCP resources safely.

[1]: https://www.jenkins.io/doc/book/installing/linux/?utm_source=chatgpt.com "Linux"
[2]: https://docs.cloud.google.com/firewall/docs/firewalls?utm_source=chatgpt.com "VPC firewall rules"
[3]: https://docs.cloud.google.com/compute/docs/ip-addresses?utm_source=chatgpt.com "IP addresses | Compute Engine"
[4]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_instance_module.html?utm_source=chatgpt.com "google.cloud.gcp_compute_instance module – Creates a ..."
[5]: https://docs.docker.com/compose/install/linux/?utm_source=chatgpt.com "Install the Docker Compose plugin | Docker Docs"
[6]: https://docs.docker.com/engine/install/linux-postinstall?utm_source=chatgpt.com "Linux post-installation steps for Docker Engine | Docker Docs"
[7]: https://docs.sonarsource.com/sonarqube-server/2026.1/server-installation/pre-installation/linux?utm_source=chatgpt.com "On Linux systems | SonarQube Server 2026.1 LTA | Sonar Documentation"
[8]: https://docs.sonarsource.com/sonarqube-community-build/server-installation/from-docker-image/set-up-and-start-container?utm_source=chatgpt.com "Set up and start your container | SonarQube Community Build | Sonar Documentation"
[9]: https://help.sonatype.com/en/sonatype-nexus-repository-system-requirements.html?utm_source=chatgpt.com "Sonatype Nexus Repository System Requirements"
[10]: https://help.sonatype.com/en/hosted-repository-for-docker.html?utm_source=chatgpt.com "Hosted Repository for Docker"
[11]: https://certbot.eff.org/instructions?os=snap&ws=nginx&utm_source=chatgpt.com "Certbot Nginx instructions - Electronic Frontier Foundation"
