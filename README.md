## Main Steps for Your DevOps Final Project

* Create **1 Google Cloud project** and enable billing.
* Create **3 Google Cloud virtual machines**:

  * VM 1: Jenkins
  * VM 2: SonarQube
  * VM 3: Nexus
* Buy or prepare **1 domain name**.
* Create subdomains:

  * `jenkins.yourdomain.com`
  * `sonar.yourdomain.com`
  * `nexus.yourdomain.com`
  * Optional: `registry.yourdomain.com`
* Install Ansible on your local computer.
* Create an Ansible playbook to build the Google Cloud infrastructure:

  * Network
  * Firewall rules
  * Static IP addresses
  * Three VMs
* Configure SSH access from your local computer to all VMs.
* Create a common Ansible role to install basic tools on every VM.
* Install Docker, Docker Compose, Portainer and Oh My Zsh where required.
* Install **Jenkins directly on VM 1**.
* Install Jenkins tools:

  * Docker
  * Docker Compose
  * Git
  * Ansible
  * `glab`
* Install **SonarQube using Docker Compose on VM 2**.
* Install PostgreSQL for SonarQube.
* Install **Nexus directly on VM 3**.
* Create Nexus repositories:

  * Docker repository
  * Helm repository
* Install Nginx on the three VMs.
* Point each domain/subdomain to the correct VM static IP address.
* Install Certbot and enable trusted HTTPS certificates.
* Connect Jenkins to:

  * GitLab
  * SonarQube
  * Nexus
* Create a Jenkins pipeline that:

  * Downloads code
  * Runs tests
  * Runs SonarQube analysis
  * Builds a Docker image
  * Pushes the Docker image to Nexus
* Create an Ansible verification playbook to check all services.
* Create an Ansible destroy playbook to remove:

  * VMs
  * Disks
  * Static IPs
  * Firewall rules
  * Network resources
* Test the full workflow:

  * Create infrastructure
  * Configure services
  * Run pipeline
  * Destroy infrastructure
  * Recreate it again
* Write the README and take screenshots for your final presentation.

### Simple Project Order

```text
1. Prepare Google Cloud
2. Prepare domain name
3. Create Ansible project
4. Create 3 VMs with Ansible
5. Install and configure Jenkins
6. Install and configure SonarQube
7. Install and configure Nexus
8. Configure domains and HTTPS
9. Connect Jenkins, SonarQube and Nexus
10. Test the Jenkins pipeline
11. Create the destroy playbook
12. Write documentation and prepare the demo
```
