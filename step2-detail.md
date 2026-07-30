# Phase 2 — Create the Ansible Project on Windows

Because Ansible does not run natively as a Windows control node, use **WSL 2 with Ubuntu**. Your Windows computer remains your local machine, but you run Ansible inside Ubuntu. Ansible’s documentation supports running the control node through WSL, although WSL is better suited to development and student projects than production infrastructure. ([Ansible Documentation][1])

```text
Windows computer
└── WSL 2
    └── Ubuntu
        ├── Ansible
        ├── Google Cloud CLI
        ├── SSH keys
        └── Your DevOps project
```

> Run **Step 1 in Windows PowerShell**.
> Run all later commands inside the **Ubuntu terminal**.

---

## Step 1 — Install WSL 2 and Ubuntu

Open **PowerShell as Administrator**.

Run:

```powershell
wsl --install -d Ubuntu
```

Restart your computer when Windows asks you.

The `wsl --install` command installs WSL and a Linux distribution; new installations normally use WSL 2. ([Microsoft Learn][2])

After restarting, open PowerShell and check:

```powershell
wsl --list --verbose
```

You should see something similar to:

```text
NAME      STATE      VERSION
Ubuntu    Running    2
```

When it shows version `1`, change it to version `2`:

```powershell
wsl --set-version Ubuntu 2
```

Then open **Ubuntu** from the Windows Start menu.

The first time Ubuntu starts, create:

* A Linux username
* A Linux password

The password will not appear while typing. That is normal.

---

## Step 2 — Update Ubuntu

From this step onward, run commands inside the **Ubuntu terminal**, not PowerShell.

Update Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
```

Install the basic tools:

```bash
sudo apt install -y \
  python3 \
  python3-pip \
  python3-venv \
  git \
  openssh-client \
  curl \
  ca-certificates \
  gnupg \
  unzip \
  jq
```

Confirm Python and Git:

```bash
python3 --version
git --version
ssh -V
```

---

## Step 3 — Create your project folder

Create the project inside the Ubuntu home directory:

```bash
mkdir -p ~/projects/devops-final-project
cd ~/projects/devops-final-project
```

Check your current directory:

```bash
pwd
```

You should see something similar to:

```text
/home/your-username/projects/devops-final-project
```

Do not place the main project under folders such as:

```text
/mnt/c/Users/...
```

Keep it under:

```text
~/projects/
```

---

## Step 4 — Create a Python virtual environment

A virtual environment keeps Ansible and its Python libraries separate from Ubuntu’s system Python.

Create it:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Your terminal should now start with:

```text
(.venv)
```

For example:

```text
(.venv) user@computer:~/projects/devops-final-project$
```

Every time you open a new Ubuntu terminal, return to the project and reactivate it:

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate
```

To leave the virtual environment:

```bash
deactivate
```

---

## Step 5 — Install Ansible

While the virtual environment is active, upgrade `pip`:

```bash
python -m pip install --upgrade pip
```

Create a Python dependency file:

```bash
cat > requirements-python.txt <<'EOF'
ansible
ansible-lint
yamllint
google-auth>=1.3.0
requests>=2.18.4
EOF
```

Install everything:

```bash
python -m pip install -r requirements-python.txt
```

Ansible officially supports installation using Python package tooling. The Google Cloud Compute modules and dynamic inventory require the `requests` and `google-auth` Python packages on your local control node. ([Ansible Documentation][3])

Verify the installation:

```bash
ansible --version
ansible-playbook --version
ansible-lint --version
yamllint --version
```

The `ansible --version` output should show that Python is coming from your `.venv` directory.

---

## Step 6 — Install Google Cloud CLI inside Ubuntu

Install the required packages:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates gnupg curl
```

Add Google Cloud’s package key:

```bash
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg \
  | sudo gpg --dearmor --yes \
  -o /usr/share/keyrings/cloud.google.gpg
```

Add the Google Cloud CLI repository:

```bash
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" \
  | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list
```

Install the CLI:

```bash
sudo apt-get update
sudo apt-get install -y google-cloud-cli
```

These are the official Debian/Ubuntu installation steps for Google Cloud CLI. ([Google Cloud Documentation][4])

Verify:

```bash
gcloud --version
```

---

## Step 7 — Connect the local machine to Google Cloud

Initialize Google Cloud CLI:

```bash
gcloud init
```

It will ask you to:

1. Sign in with your Google account.
2. Select your Google Cloud project.
3. Optionally select a default region and zone.

Then create Application Default Credentials for Ansible:

```bash
gcloud auth application-default login
```

A browser should open. Sign in with the Google account that has permission to manage your project.

When the browser does not open, use:

```bash
gcloud auth application-default login --no-launch-browser
```

Google recommends user Application Default Credentials for local development environments. This also avoids downloading a long-lived service-account key for your student project. ([Google Cloud Documentation][5])

Set your project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Replace `YOUR_PROJECT_ID` with your real project ID, for example:

```bash
gcloud config set project devops-final-project-123456
```

Set the quota project for local credentials:

```bash
gcloud auth application-default set-quota-project YOUR_PROJECT_ID
```

Verify your configuration:

```bash
gcloud auth list
gcloud config list
gcloud projects describe YOUR_PROJECT_ID
```

Do not use the Google Cloud **project name** where the command requires the **project ID**.

Example:

```text
Project name: DevOps Final Project
Project ID:   devops-final-project-123456
```

Use:

```text
devops-final-project-123456
```

---

## Step 8 — Enable the required Google Cloud APIs

Enable Compute Engine:

```bash
gcloud services enable compute.googleapis.com
```

When you plan to use Google Cloud DNS, also enable:

```bash
gcloud services enable dns.googleapis.com
```

Check enabled services:

```bash
gcloud services list --enabled
```

At minimum, make sure you can see:

```text
compute.googleapis.com
```

---

## Step 9 — Select a region and zone

List available regions:

```bash
gcloud compute regions list
```

After choosing a region, list its zones:

```bash
gcloud compute zones list
```

Set your chosen region:

```bash
gcloud config set compute/region YOUR_REGION
```

Set your chosen zone:

```bash
gcloud config set compute/zone YOUR_ZONE
```

Example format:

```bash
gcloud config set compute/region REGION_NAME
gcloud config set compute/zone ZONE_NAME
```

Check your configuration:

```bash
gcloud config get-value compute/region
gcloud config get-value compute/zone
```

Use the same region and zone later in your Ansible variables.

---

## Step 10 — Create an SSH key

Ansible will use SSH to connect to Jenkins, SonarQube and Nexus after the VMs are created.

Create the `.ssh` directory:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "ansible-gcp"
```

When asked where to save it, press **Enter** to use:

```text
/home/your-username/.ssh/id_ed25519
```

Use a passphrase for better security.

Start the SSH agent:

```bash
eval "$(ssh-agent -s)"
```

Add the private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Check that the files exist:

```bash
ls -la ~/.ssh/
```

You should have:

```text
id_ed25519       # Private key—never share or commit
id_ed25519.pub   # Public key—safe to put on the VMs
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Your infrastructure playbook will later add this public key to the three VMs.

---

# Step 11 — Create the Ansible folder structure

Make sure you are inside the project:

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate
```

Create the main directories:

```bash
mkdir -p \
  inventories \
  group_vars \
  playbooks \
  roles
```

Create the Ansible roles:

```bash
for role in \
  gcp_infrastructure \
  common \
  docker \
  portainer \
  ohmyzsh \
  jenkins \
  sonarqube \
  nexus \
  nginx \
  certbot \
  verification
do
  ansible-galaxy role init "roles/$role"
done
```

Create the main files:

```bash
touch \
  ansible.cfg \
  requirements.yml \
  README.md \
  .gitignore \
  inventories/gcp_compute.yml \
  group_vars/all.yml \
  group_vars/vault.yml \
  playbooks/check-controller.yml \
  playbooks/create-infrastructure.yml \
  playbooks/configure-servers.yml \
  playbooks/configure-dns.yml \
  playbooks/configure-https.yml \
  playbooks/verify.yml \
  playbooks/destroy-infrastructure.yml
```

Your project should look like:

```text
devops-final-project/
├── .venv/
├── ansible.cfg
├── requirements-python.txt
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
│   ├── check-controller.yml
│   ├── create-infrastructure.yml
│   ├── configure-servers.yml
│   ├── configure-dns.yml
│   ├── configure-https.yml
│   ├── verify.yml
│   └── destroy-infrastructure.yml
│
└── roles/
    ├── gcp_infrastructure/
    ├── common/
    ├── docker/
    ├── portainer/
    ├── ohmyzsh/
    ├── jenkins/
    ├── sonarqube/
    ├── nexus/
    ├── nginx/
    ├── certbot/
    └── verification/
```

---

# Step 12 — Configure `ansible.cfg`

Open the file:

```bash
nano ansible.cfg
```

Paste:

```ini
[defaults]
inventory = inventories/gcp_compute.yml
roles_path = roles
interpreter_python = auto_silent
retry_files_enabled = False
timeout = 30

[inventory]
enable_plugins = google.cloud.gcp_compute, yaml, ini
```

Save in Nano:

```text
Ctrl + O
Enter
Ctrl + X
```

Check that Ansible detects the configuration:

```bash
ansible-config dump --only-changed
```

---

# Step 13 — Create `requirements.yml`

Open:

```bash
nano requirements.yml
```

Paste:

```yaml
---
collections:
  - name: google.cloud

  - name: community.general

  - name: community.docker

  - name: ansible.posix
```

Install the collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

Verify them:

```bash
ansible-galaxy collection list
```

Confirm that the Google Compute modules are available:

```bash
ansible-doc google.cloud.gcp_compute_instance
```

Confirm that the dynamic inventory plugin is available:

```bash
ansible-doc -t inventory google.cloud.gcp_compute
```

The `google.cloud` collection provides the Compute Engine instance module and Google Compute dynamic inventory plugin. ([Ansible Documentation][6])

---

# Step 14 — Configure the main variables

Open:

```bash
nano group_vars/all.yml
```

Paste:

```yaml
---
# Google Cloud
gcp_project_id: "YOUR_PROJECT_ID"
gcp_region: "YOUR_REGION"
gcp_zone: "YOUR_ZONE"
gcp_auth_kind: "application"

# Network
gcp_network_name: "devops-final-vpc"
gcp_subnet_name: "devops-final-subnet"
gcp_subnet_cidr: "10.10.0.0/24"

# VM names
jenkins_vm_name: "jenkins-vm"
sonarqube_vm_name: "sonarqube-vm"
nexus_vm_name: "nexus-vm"

# SSH
ansible_user: "ansible"
ansible_ssh_private_key_file: "{{ lookup('env', 'HOME') }}/.ssh/id_ed25519"
ssh_public_key_file: "{{ lookup('env', 'HOME') }}/.ssh/id_ed25519.pub"
```

Replace these values:

```yaml
gcp_project_id: "YOUR_PROJECT_ID"
gcp_region: "YOUR_REGION"
gcp_zone: "YOUR_ZONE"
```

For example:

```yaml
gcp_project_id: "devops-final-project-123456"
gcp_region: "YOUR_SELECTED_REGION"
gcp_zone: "YOUR_SELECTED_ZONE"
```

Do not add passwords or private keys to this file.

---

# Step 15 — Configure Google Cloud dynamic inventory

Open:

```bash
nano inventories/gcp_compute.yml
```

Paste:

```yaml
---
plugin: google.cloud.gcp_compute

projects:
  - "YOUR_PROJECT_ID"

auth_kind: application

filters:
  - status = RUNNING

hostnames:
  - name

keyed_groups:
  - prefix: service
    key: labels.service

compose:
  ansible_host: networkInterfaces[0].accessConfigs[0].natIP
```

Replace:

```yaml
- "YOUR_PROJECT_ID"
```

with your real Google Cloud project ID.

The filename must end in `gcp_compute.yml` or `gcp_compute.yaml` for the inventory plugin to recognize it. The plugin can build inventory from running Compute Engine instances and assign their public IPs as `ansible_host`. ([Ansible Documentation][7])

Later, when the VMs have labels such as:

```yaml
service: jenkins
service: sonarqube
service: nexus
```

Ansible will create groups similar to:

```text
service_jenkins
service_sonarqube
service_nexus
```

---

# Step 16 — Protect secret files

Open:

```bash
nano .gitignore
```

Paste:

```gitignore
# Python
.venv/
__pycache__/
*.pyc

# Ansible
*.retry
.vault_pass
vault-password*

# Credentials and secrets
credentials/
.env
*.pem
*.key

# Editor files
.vscode/
.idea/
```

Your SSH private key is stored outside the project under:

```text
~/.ssh/id_ed25519
```

Never copy it into your Git repository.

---

# Step 17 — Create a local test playbook

Open:

```bash
nano playbooks/check-controller.yml
```

Paste:

```yaml
---
- name: Check the local Ansible control machine
  hosts: localhost
  connection: local
  gather_facts: true

  tasks:
    - name: Display readiness message
      ansible.builtin.debug:
        msg:
          - "Ansible controller is ready."
          - "Project: {{ gcp_project_id }}"
          - "Region: {{ gcp_region }}"
          - "Zone: {{ gcp_zone }}"
          - "Python: {{ ansible_python_version }}"
```

Run it:

```bash
ansible-playbook -i localhost, playbooks/check-controller.yml
```

Successful output should include:

```text
failed=0
```

---

# Step 18 — Test Google Cloud access

Test the Google Cloud CLI:

```bash
gcloud compute networks list \
  --project YOUR_PROJECT_ID
```

Test your Application Default Credentials:

```bash
gcloud auth application-default print-access-token > /dev/null \
  && echo "Google Cloud ADC authentication is working"
```

Check the dynamic inventory:

```bash
ansible-inventory \
  -i inventories/gcp_compute.yml \
  --graph
```

Because you have not created the three VMs yet, the graph may be empty. The important result is that you do not receive:

* Missing collection errors
* Missing `google-auth` errors
* Authentication errors
* Invalid inventory configuration errors

Run a syntax check:

```bash
ansible-playbook \
  playbooks/create-infrastructure.yml \
  --syntax-check
```

The playbook is currently empty, so you will add its content during the next phase.

---

# Step 19 — Initialize Git

Configure your Git identity:

```bash
git config --global user.name "YOUR_NAME"
git config --global user.email "YOUR_EMAIL"
```

Initialize the repository:

```bash
git init
git add .
git commit -m "Initialize Ansible project"
```

Check:

```bash
git status
```

Your `.venv` directory and secret files should not appear in the commit.

---

# Step 20 — Daily command to open the project

Every time you restart your computer:

1. Open Ubuntu.
2. Run:

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate
```

3. Confirm Ansible:

```bash
ansible --version
```

4. Confirm Google Cloud:

```bash
gcloud config get-value project
```

---

## Phase 2 is complete when all these work

```bash
ansible --version
```

```bash
gcloud --version
```

```bash
gcloud projects describe YOUR_PROJECT_ID
```

```bash
ansible-galaxy collection list
```

```bash
ansible-doc google.cloud.gcp_compute_instance
```

```bash
ansible-playbook -i localhost, playbooks/check-controller.yml
```

```bash
ansible-inventory -i inventories/gcp_compute.yml --graph
```

At this point, your Windows computer is ready to run the next phase:

```text
create-infrastructure.yml
        ↓
Create VPC and firewall
        ↓
Create static IP addresses
        ↓
Create Jenkins VM
        ↓
Create SonarQube VM
        ↓
Create Nexus VM
```

[1]: https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html "Installing Ansible — Ansible Community Documentation"
[2]: https://learn.microsoft.com/en-us/windows/wsl/install?utm_source=chatgpt.com "How to install Linux on Windows with WSL"
[3]: https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html?utm_source=chatgpt.com "Installing Ansible — Ansible Community Documentation"
[4]: https://docs.cloud.google.com/sdk/docs/install-sdk "Quickstart: Install the Google Cloud CLI  |  Google Cloud SDK  |  Google Cloud Documentation"
[5]: https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment "Set up ADC for a local development environment  |  Authentication  |  Google Cloud Documentation"
[6]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_instance_module.html "google.cloud.gcp_compute_instance module – Creates a GCP Instance — Ansible Community Documentation"
[7]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_inventory.html "google.cloud.gcp_compute inventory – Google Cloud Compute Engine inventory source — Ansible Community Documentation"
