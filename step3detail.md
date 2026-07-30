# Phase 3 — Create the Three Google Cloud VMs with Ansible

In this phase, your playbook will create:

```text
Google Cloud project
├── Custom VPC
├── Subnet
├── Firewall rules
├── Three static public IPs
├── Jenkins VM
├── SonarQube VM
└── Nexus VM
```

The official `google.cloud` Ansible collection provides modules for VPC networks, subnets, firewall rules, static addresses, disks and Compute Engine instances. A custom VPC does not automatically include the ingress firewall rules you need, so the playbook must create them explicitly. ([Ansible Documentation][1])

---

## Step 1 — Open the project

Open Ubuntu WSL:

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate
```

Check your authentication:

```bash
gcloud auth application-default print-access-token > /dev/null \
  && echo "ADC is working"
```

Check the active project:

```bash
gcloud config get-value project
```

Expected:

```text
project-a6c4f43c-9b5b-43d9-ba6
```

---

## Step 2 — Check your region and zone

Run:

```bash
gcloud config get-value compute/region
gcloud config get-value compute/zone
```

When they are not configured, list available zones:

```bash
gcloud compute zones list --filter="status=UP"
```

Choose one region and one zone, then configure them:

```bash
gcloud config set compute/region YOUR_REGION
gcloud config set compute/zone YOUR_ZONE
```

Example only:

```bash
gcloud config set compute/region asia-southeast1
gcloud config set compute/zone asia-southeast1-b
```

Confirm:

```bash
gcloud config get-value compute/region
gcloud config get-value compute/zone
```

Check whether your selected zone supports the machine type:

```bash
gcloud compute machine-types describe e2-standard-2 \
  --zone="$(gcloud config get-value compute/zone)"
```

An `e2-standard-2` VM provides 2 vCPUs and 8 GB of memory. This is a reasonable student-project starting size for each server. SonarQube documents 4 GB as the small-installation RAM requirement, while current Nexus guidance lists 8 GB as the minimum allowable host memory. ([Google Cloud Documentation][2])

---

## Step 3 — Find your public IP address

Run:

```bash
curl -4 -s https://checkip.amazonaws.com
```

Example output:

```text
123.123.123.123
```

Your SSH firewall CIDR will be:

```text
123.123.123.123/32
```

Do not use `0.0.0.0/0` for SSH unless it is only a temporary troubleshooting measure.

---

## Step 4 — Update `group_vars/all.yml`

Open the file:

```bash
nano group_vars/all.yml
```

Replace its content with the following. Change the region, zone and public IP.

```yaml
---
# Google Cloud authentication
gcp_project_id: "project-a6c4f43c-9b5b-43d9-ba6"
gcp_auth_kind: "application"

# Change these to your selected location
gcp_region: "YOUR_REGION"
gcp_zone: "YOUR_ZONE"

# Network
gcp_network_name: "devops-final-vpc"
gcp_subnet_name: "devops-final-subnet"
gcp_subnet_cidr: "10.10.0.0/24"

# Replace this with your public IP followed by /32
allowed_ssh_cidr: "YOUR_PUBLIC_IP/32"

# Operating system
gcp_source_image: "projects/debian-cloud/global/images/family/debian-12"
gcp_disk_type: "pd-balanced"

# Jenkins VM
jenkins_vm_name: "jenkins-vm"
jenkins_machine_type: "e2-standard-2"
jenkins_disk_size: 30
jenkins_ip_name: "jenkins-public-ip"

# SonarQube VM
sonarqube_vm_name: "sonarqube-vm"
sonarqube_machine_type: "e2-standard-2"
sonarqube_disk_size: 40
sonarqube_ip_name: "sonarqube-public-ip"

# Nexus VM
nexus_vm_name: "nexus-vm"
nexus_machine_type: "e2-standard-2"
nexus_disk_size: 50
nexus_ip_name: "nexus-public-ip"

# SSH connection used by Ansible
ansible_user: "ansible"
ssh_public_key_file: "{{ lookup('env', 'HOME') }}/.ssh/id_ed25519.pub"
ansible_ssh_private_key_file: "{{ lookup('env', 'HOME') }}/.ssh/id_ed25519"
ansible_ssh_common_args: "-o StrictHostKeyChecking=accept-new"
```

Google Cloud currently offers Debian 12 through the `debian-cloud` image project and the `debian-12` image family. Image families automatically point to the latest image in that family. ([Google Cloud Documentation][3])

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

Review the values:

```bash
cat group_vars/all.yml
```

Make sure these are not placeholders:

```yaml
gcp_region: "YOUR_REGION"
gcp_zone: "YOUR_ZONE"
allowed_ssh_cidr: "YOUR_PUBLIC_IP/32"
```

---

## Step 5 — Create the infrastructure playbook

Open:

```bash
nano playbooks/create-infrastructure.yml
```

Paste:

```yaml
---
- name: Create DevOps infrastructure on Google Cloud
  hosts: localhost
  connection: local
  gather_facts: false

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  pre_tasks:
    - name: Validate required variables
      ansible.builtin.assert:
        that:
          - gcp_project_id | length > 0
          - gcp_region | length > 0
          - gcp_zone | length > 0
          - allowed_ssh_cidr | length > 0
          - gcp_region != "YOUR_REGION"
          - gcp_zone != "YOUR_ZONE"
          - allowed_ssh_cidr != "YOUR_PUBLIC_IP/32"
        fail_msg: >-
          Update gcp_region, gcp_zone and allowed_ssh_cidr
          in group_vars/all.yml before continuing.

    - name: Check SSH public key
      ansible.builtin.stat:
        path: "{{ ssh_public_key_file }}"
      register: ssh_public_key

    - name: Fail when SSH public key does not exist
      ansible.builtin.assert:
        that:
          - ssh_public_key.stat.exists
        fail_msg: "SSH public key was not found at {{ ssh_public_key_file }}"

  roles:
    - role: gcp_infrastructure
```

Save and exit.

---

## Step 6 — Create the infrastructure role

Open:

```bash
nano roles/gcp_infrastructure/tasks/main.yml
```

Delete the existing content and paste the following.

### 6.1 Create the VPC and subnet

```yaml
---
- name: Create custom VPC network
  google.cloud.gcp_compute_network:
    name: "{{ gcp_network_name }}"
    auto_create_subnetworks: false
    routing_mode: REGIONAL
    description: "VPC for DevOps final project"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: devops_network

- name: Create VPC subnet
  google.cloud.gcp_compute_subnetwork:
    name: "{{ gcp_subnet_name }}"
    region: "{{ gcp_region }}"
    network: "{{ devops_network }}"
    ip_cidr_range: "{{ gcp_subnet_cidr }}"
    private_ip_google_access: true
    description: "Subnet for Jenkins, SonarQube and Nexus"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: devops_subnet
```

The network is global, but the subnet belongs to one region. Instances created in the custom network should reference the subnet explicitly. ([Ansible Documentation][4])

### 6.2 Create firewall rules

Continue in the same file:

```yaml
- name: Allow SSH from administrator public IP
  google.cloud.gcp_compute_firewall:
    name: "devops-allow-ssh"
    network: "{{ devops_network }}"
    direction: INGRESS
    source_ranges:
      - "{{ allowed_ssh_cidr }}"
    target_tags:
      - "devops-server"
    allowed:
      - ip_protocol: tcp
        ports:
          - "22"
    description: "Allow SSH from the Ansible control machine"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present

- name: Allow public HTTP and HTTPS
  google.cloud.gcp_compute_firewall:
    name: "devops-allow-web"
    network: "{{ devops_network }}"
    direction: INGRESS
    source_ranges:
      - "0.0.0.0/0"
    target_tags:
      - "web-server"
    allowed:
      - ip_protocol: tcp
        ports:
          - "80"
          - "443"
    description: "Allow public HTTP and HTTPS access"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present

- name: Allow communication between project servers
  google.cloud.gcp_compute_firewall:
    name: "devops-allow-internal"
    network: "{{ devops_network }}"
    direction: INGRESS
    source_ranges:
      - "{{ gcp_subnet_cidr }}"
    target_tags:
      - "devops-server"
    allowed:
      - ip_protocol: all
    description: "Allow internal communication inside project subnet"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
```

The firewall module supports source CIDR ranges, target tags and protocol/port allow rules. We are exposing only SSH, HTTP and HTTPS publicly; application ports such as Jenkins `8080`, SonarQube `9000` and Nexus `8081` remain private. ([Ansible Documentation][5])

### 6.3 Reserve three static public IPs

Continue:

```yaml
- name: Reserve Jenkins static public IP
  google.cloud.gcp_compute_address:
    name: "{{ jenkins_ip_name }}"
    region: "{{ gcp_region }}"
    address_type: EXTERNAL
    network_tier: PREMIUM
    description: "Static public IP for Jenkins"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: jenkins_address

- name: Reserve SonarQube static public IP
  google.cloud.gcp_compute_address:
    name: "{{ sonarqube_ip_name }}"
    region: "{{ gcp_region }}"
    address_type: EXTERNAL
    network_tier: PREMIUM
    description: "Static public IP for SonarQube"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: sonarqube_address

- name: Reserve Nexus static public IP
  google.cloud.gcp_compute_address:
    name: "{{ nexus_ip_name }}"
    region: "{{ gcp_region }}"
    address_type: EXTERNAL
    network_tier: PREMIUM
    description: "Static public IP for Nexus"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: nexus_address
```

Static external IPs remain assigned to the service when a VM is recreated, which will later allow your domain records to keep pointing at the same addresses. ([Ansible Documentation][6])

### 6.4 Create the boot disks

Continue:

```yaml
- name: Create Jenkins boot disk
  google.cloud.gcp_compute_disk:
    name: "{{ jenkins_vm_name }}-boot"
    size_gb: "{{ jenkins_disk_size }}"
    type: "projects/{{ gcp_project_id }}/zones/{{ gcp_zone }}/diskTypes/{{ gcp_disk_type }}"
    source_image: "{{ gcp_source_image }}"
    zone: "{{ gcp_zone }}"
    labels:
      environment: "final-project"
      service: "jenkins"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: jenkins_boot_disk

- name: Create SonarQube boot disk
  google.cloud.gcp_compute_disk:
    name: "{{ sonarqube_vm_name }}-boot"
    size_gb: "{{ sonarqube_disk_size }}"
    type: "projects/{{ gcp_project_id }}/zones/{{ gcp_zone }}/diskTypes/{{ gcp_disk_type }}"
    source_image: "{{ gcp_source_image }}"
    zone: "{{ gcp_zone }}"
    labels:
      environment: "final-project"
      service: "sonarqube"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: sonarqube_boot_disk

- name: Create Nexus boot disk
  google.cloud.gcp_compute_disk:
    name: "{{ nexus_vm_name }}-boot"
    size_gb: "{{ nexus_disk_size }}"
    type: "projects/{{ gcp_project_id }}/zones/{{ gcp_zone }}/diskTypes/{{ gcp_disk_type }}"
    source_image: "{{ gcp_source_image }}"
    zone: "{{ gcp_zone }}"
    labels:
      environment: "final-project"
      service: "nexus"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: nexus_boot_disk
```

The disk module can create persistent disks from a public image family and attach them later to Compute Engine instances. ([Ansible Documentation][7])

### 6.5 Create the Jenkins VM

Continue:

```yaml
- name: Create Jenkins VM
  google.cloud.gcp_compute_instance:
    name: "{{ jenkins_vm_name }}"
    machine_type: "{{ jenkins_machine_type }}"

    disks:
      - boot: true
        auto_delete: false
        source: "{{ jenkins_boot_disk }}"

    network_interfaces:
      - network: "{{ devops_network }}"
        subnetwork: "{{ devops_subnet }}"
        access_configs:
          - name: "External NAT"
            type: "ONE_TO_ONE_NAT"
            nat_ip: "{{ jenkins_address }}"
            network_tier: PREMIUM

    metadata:
      ssh-keys: "{{ ansible_user }}:{{ lookup('ansible.builtin.file', ssh_public_key_file) }}"

    labels:
      environment: "final-project"
      managed_by: "ansible"
      service: "jenkins"

    tags:
      tag_values:
        - "devops-server"
        - "web-server"

    scheduling:
      automatic_restart: true
      on_host_maintenance: MIGRATE
      preemptible: false

    deletion_protection: false
    zone: "{{ gcp_zone }}"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: jenkins_instance
```

### 6.6 Create the SonarQube VM

Continue:

```yaml
- name: Create SonarQube VM
  google.cloud.gcp_compute_instance:
    name: "{{ sonarqube_vm_name }}"
    machine_type: "{{ sonarqube_machine_type }}"

    disks:
      - boot: true
        auto_delete: false
        source: "{{ sonarqube_boot_disk }}"

    network_interfaces:
      - network: "{{ devops_network }}"
        subnetwork: "{{ devops_subnet }}"
        access_configs:
          - name: "External NAT"
            type: "ONE_TO_ONE_NAT"
            nat_ip: "{{ sonarqube_address }}"
            network_tier: PREMIUM

    metadata:
      ssh-keys: "{{ ansible_user }}:{{ lookup('ansible.builtin.file', ssh_public_key_file) }}"

    labels:
      environment: "final-project"
      managed_by: "ansible"
      service: "sonarqube"

    tags:
      tag_values:
        - "devops-server"
        - "web-server"

    scheduling:
      automatic_restart: true
      on_host_maintenance: MIGRATE
      preemptible: false

    deletion_protection: false
    zone: "{{ gcp_zone }}"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: sonarqube_instance
```

### 6.7 Create the Nexus VM

Continue:

```yaml
- name: Create Nexus VM
  google.cloud.gcp_compute_instance:
    name: "{{ nexus_vm_name }}"
    machine_type: "{{ nexus_machine_type }}"

    disks:
      - boot: true
        auto_delete: false
        source: "{{ nexus_boot_disk }}"

    network_interfaces:
      - network: "{{ devops_network }}"
        subnetwork: "{{ devops_subnet }}"
        access_configs:
          - name: "External NAT"
            type: "ONE_TO_ONE_NAT"
            nat_ip: "{{ nexus_address }}"
            network_tier: PREMIUM

    metadata:
      ssh-keys: "{{ ansible_user }}:{{ lookup('ansible.builtin.file', ssh_public_key_file) }}"

    labels:
      environment: "final-project"
      managed_by: "ansible"
      service: "nexus"

    tags:
      tag_values:
        - "devops-server"
        - "web-server"

    scheduling:
      automatic_restart: true
      on_host_maintenance: MIGRATE
      preemptible: false

    deletion_protection: false
    zone: "{{ gcp_zone }}"
    project: "{{ gcp_project_id }}"
    auth_kind: "{{ gcp_auth_kind }}"
    state: present
  register: nexus_instance
```

The instance module supports disks, network/subnetwork references, reserved external addresses, metadata, labels and network tags. A reserved external address must be in the same region as the instance’s zone. ([Ansible Documentation][8])

### 6.8 Wait for SSH and display the results

Add this at the bottom:

```yaml
- name: Wait for Jenkins SSH
  ansible.builtin.wait_for:
    host: "{{ jenkins_address.address }}"
    port: 22
    delay: 10
    timeout: 300
    state: started

- name: Wait for SonarQube SSH
  ansible.builtin.wait_for:
    host: "{{ sonarqube_address.address }}"
    port: 22
    delay: 10
    timeout: 300
    state: started

- name: Wait for Nexus SSH
  ansible.builtin.wait_for:
    host: "{{ nexus_address.address }}"
    port: 22
    delay: 10
    timeout: 300
    state: started

- name: Display infrastructure summary
  ansible.builtin.debug:
    msg:
      - "Infrastructure creation completed."
      - "Jenkins IP: {{ jenkins_address.address }}"
      - "SonarQube IP: {{ sonarqube_address.address }}"
      - "Nexus IP: {{ nexus_address.address }}"
      - "SSH user: {{ ansible_user }}"
```

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

---

## Step 7 — Validate the YAML

Run:

```bash
yamllint playbooks/create-infrastructure.yml
```

```bash
yamllint roles/gcp_infrastructure/tasks/main.yml
```

Run Ansible syntax validation:

```bash
ansible-playbook playbooks/create-infrastructure.yml --syntax-check
```

Expected:

```text
playbook: playbooks/create-infrastructure.yml
```

Also run:

```bash
ansible-lint playbooks/create-infrastructure.yml
```

Resolve syntax errors before creating resources.

---

## Step 8 — Enable Compute Engine

Run:

```bash
gcloud services enable compute.googleapis.com \
  --project project-a6c4f43c-9b5b-43d9-ba6
```

Confirm:

```bash
gcloud services list --enabled \
  --project project-a6c4f43c-9b5b-43d9-ba6 \
  --filter="NAME:compute.googleapis.com"
```

---

## Step 9 — Preview the Ansible execution

You can try check mode:

```bash
ansible-playbook playbooks/create-infrastructure.yml --check
```

Some cloud modules may still need to contact Google Cloud during check mode. The important next validation is the syntax check.

---

## Step 10 — Create the infrastructure

Run:

```bash
ansible-playbook playbooks/create-infrastructure.yml
```

For more information while it runs:

```bash
ansible-playbook playbooks/create-infrastructure.yml -v
```

The process may take several minutes.

Successful output should finish with:

```text
PLAY RECAP
localhost : ok=... changed=... unreachable=0 failed=0
```

It should also print:

```text
Jenkins IP: ...
SonarQube IP: ...
Nexus IP: ...
```

---

## Step 11 — Verify the resources with Google Cloud CLI

List the VMs:

```bash
gcloud compute instances list \
  --project project-a6c4f43c-9b5b-43d9-ba6
```

Expected names:

```text
jenkins-vm
sonarqube-vm
nexus-vm
```

List static IP addresses:

```bash
gcloud compute addresses list \
  --project project-a6c4f43c-9b5b-43d9-ba6
```

List the firewall rules:

```bash
gcloud compute firewall-rules list \
  --project project-a6c4f43c-9b5b-43d9-ba6 \
  --filter="name~'^devops-'"
```

List the network and subnet:

```bash
gcloud compute networks list \
  --project project-a6c4f43d-9b5b-43d9-ba6
```

```bash
gcloud compute networks subnets list \
  --project project-a6c4f43d-9b5b-43d9-ba6
```

---

## Step 12 — Configure dynamic inventory

Open:

```bash
nano inventories/gcp_compute.yml
```

Use:

```yaml
---
plugin: google.cloud.gcp_compute

projects:
  - "project-a6c4f43d-9b5b-43d9-ba6"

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

cache: false
```

The filename must end with `gcp_compute.yml` or `gcp_compute.yaml`. The inventory plugin can discover running Compute Engine instances and create groups from instance labels. ([Ansible Documentation][9])

Check the inventory:

```bash
ansible-inventory -i inventories/gcp_compute.yml --graph
```

Expected structure:

```text
@all:
  |--@service_jenkins:
  |  |--jenkins-vm
  |--@service_sonarqube:
  |  |--sonarqube-vm
  |--@service_nexus:
  |  |--nexus-vm
```

View full host data:

```bash
ansible-inventory -i inventories/gcp_compute.yml --list
```

---

## Step 13 — Test SSH manually

Get the IP addresses:

```bash
gcloud compute instances list \
  --format="table(name,networkInterfaces[0].accessConfigs[0].natIP)"
```

Test Jenkins:

```bash
ssh -i ~/.ssh/id_ed25519 ansible@JENKINS_PUBLIC_IP
```

After connecting:

```bash
hostname
whoami
exit
```

Expected:

```text
jenkins-vm
ansible
```

Repeat for SonarQube and Nexus.

---

## Step 14 — Test all machines with Ansible

Run:

```bash
ansible -i inventories/gcp_compute.yml all -m ping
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

Test each group:

```bash
ansible service_jenkins -m ping
```

```bash
ansible service_sonarqube -m ping
```

```bash
ansible service_nexus -m ping
```

---

## Common errors

### SSH times out

Your public IP probably changed.

Check it again:

```bash
curl -4 -s https://checkip.amazonaws.com
```

Update:

```yaml
allowed_ssh_cidr: "NEW_PUBLIC_IP/32"
```

Run the playbook again:

```bash
ansible-playbook playbooks/create-infrastructure.yml
```

### Machine type unavailable

Check:

```bash
gcloud compute machine-types describe e2-standard-2 \
  --zone="YOUR_ZONE"
```

Choose another zone in the same region and update:

```yaml
gcp_zone: "NEW_ZONE"
```

### Quota exceeded

Check your quota:

```bash
gcloud compute project-info describe \
  --project project-a6c4f43d-9b5b-43d9-ba6
```

You may need to request additional CPU quota or temporarily use smaller VMs. Do not reduce the Nexus VM below its current documented memory requirement for the final deployment. ([Sonatype Help][10])

### Permission denied

Confirm the active account and project:

```bash
gcloud auth list
gcloud config get-value project
```

Test whether the account can list Compute Engine resources:

```bash
gcloud compute instances list \
  --project project-a6c4f43d-9b5b-43d9-ba6
```

---

# Phase 3 completion checklist

Phase 3 is complete when these commands succeed:

```bash
gcloud compute instances list
```

```bash
gcloud compute addresses list
```

```bash
ansible-inventory -i inventories/gcp_compute.yml --graph
```

```bash
ansible -i inventories/gcp_compute.yml all -m ping
```

And you have:

```text
✓ Jenkins VM
✓ SonarQube VM
✓ Nexus VM
✓ Three static public IP addresses
✓ Custom VPC and subnet
✓ SSH firewall rule
✓ HTTP and HTTPS firewall rule
✓ Working Ansible SSH connection
```

The next phase is **Phase 4 — configure all three servers with the common role**, including system updates, hostname configuration, common packages, security settings and Oh My Zsh.

[1]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_network_module.html "google.cloud.gcp_compute_network module – Creates a GCP Network — Ansible Community Documentation"
[2]: https://docs.cloud.google.com/compute/docs/general-purpose-machines?utm_source=chatgpt.com "General-purpose machine family for Compute Engine  |  Google Cloud Documentation"
[3]: https://docs.cloud.google.com/compute/docs/images/os-details?hl=en&utm_source=chatgpt.com "Operating system details  |  Compute Engine  |  Google Cloud Documentation"
[4]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_subnetwork_module.html "google.cloud.gcp_compute_subnetwork module – Creates a GCP Subnetwork — Ansible Community Documentation"
[5]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_firewall_module.html "google.cloud.gcp_compute_firewall module – Creates a GCP Firewall — Ansible Community Documentation"
[6]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_address_module.html "google.cloud.gcp_compute_address module – Creates a GCP Address — Ansible Community Documentation"
[7]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_disk_module.html "google.cloud.gcp_compute_disk module – Creates a GCP Disk — Ansible Community Documentation"
[8]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_instance_module.html "google.cloud.gcp_compute_instance module – Creates a GCP Instance — Ansible Community Documentation"
[9]: https://docs.ansible.com/projects/ansible/latest/collections/google/cloud/gcp_compute_inventory.html?utm_source=chatgpt.com "google.cloud.gcp_compute inventory - Ansible documentation"
[10]: https://help.sonatype.com/en/nexus-repository-memory-overview.html?utm_source=chatgpt.com "Nexus Repository Memory Overview"
