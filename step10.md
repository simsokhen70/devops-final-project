# Phase 10 — Connect Jenkins, SonarQube, GitLab and Nexus

This phase will complete the CI/CD workflow:

```text
GitLab source code
        ↓
Jenkins Pipeline
        ↓
Tests
        ↓
SonarQube analysis
        ↓
Quality Gate
        ↓
Docker image build
        ↓
Push image to Nexus
```

The Jenkins Plugin Installation Manager downloads requested plugins and their dependencies. Version `2.15.0` is the current release and can inspect your Jenkins WAR to select compatible plugin versions. ([GitHub][1])

---

## Part A — Install Jenkins plugins with Ansible

### 1. Create a separate plugin role

```bash
cd ~/projects/devops-final-project
source .venv/bin/activate

ansible-galaxy role init roles/jenkins_plugins
```

### 2. Configure role defaults

Open:

```bash
nano roles/jenkins_plugins/defaults/main.yml
```

Paste:

```yaml
---
jenkins_plugin_manager_version: "2.15.0"

jenkins_plugin_manager_jar: >-
  /opt/jenkins-plugin-manager-{{
  jenkins_plugin_manager_version }}.jar

jenkins_war_path: "/usr/share/java/jenkins.war"
jenkins_plugins_directory: "/var/lib/jenkins/plugins"
jenkins_plugins_manifest: "/etc/jenkins/plugins.txt"
jenkins_plugins_marker: "/var/lib/jenkins/.plugins-installed"

jenkins_required_plugins:
  - configuration-as-code
  - workflow-aggregator
  - git
  - gitlab-plugin
  - credentials-binding
  - docker-workflow
  - sonar
  - ssh-agent
  - pipeline-stage-view
  - ws-cleanup
```

These plugins provide Pipeline, Git, GitLab integration, credentials handling, Docker Pipeline support, SonarQube integration and workspace cleanup.

### 3. Create the plugin-list template

```bash
mkdir -p roles/jenkins_plugins/templates
nano roles/jenkins_plugins/templates/plugins.txt.j2
```

Paste:

```jinja2
# Managed by Ansible.
{% for plugin in jenkins_required_plugins %}
{{ plugin }}
{% endfor %}
```

### 4. Create the role tasks

Open:

```bash
nano roles/jenkins_plugins/tasks/main.yml
```

Paste:

```yaml
---
- name: Verify Jenkins WAR exists
  ansible.builtin.stat:
    path: "{{ jenkins_war_path }}"
  register: jenkins_war_file

- name: Fail when Jenkins WAR is missing
  ansible.builtin.assert:
    that:
      - jenkins_war_file.stat.exists
    fail_msg: "Jenkins WAR was not found at {{ jenkins_war_path }}"

- name: Create Jenkins configuration directory
  ansible.builtin.file:
    path: /etc/jenkins
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Install Jenkins plugin manifest
  ansible.builtin.template:
    src: plugins.txt.j2
    dest: "{{ jenkins_plugins_manifest }}"
    owner: root
    group: root
    mode: "0644"
  register: jenkins_plugin_manifest_result

- name: Download Jenkins Plugin Installation Manager
  ansible.builtin.get_url:
    url: >-
      https://github.com/jenkinsci/plugin-installation-manager-tool/releases/download/{{
      jenkins_plugin_manager_version
      }}/jenkins-plugin-manager-{{
      jenkins_plugin_manager_version }}.jar
    dest: "{{ jenkins_plugin_manager_jar }}"
    owner: root
    group: root
    mode: "0644"

- name: Check plugin installation marker
  ansible.builtin.stat:
    path: "{{ jenkins_plugins_marker }}"
  register: jenkins_plugin_marker

- name: Install required Jenkins plugins
  when:
    - >-
      jenkins_plugin_manifest_result.changed or
      not jenkins_plugin_marker.stat.exists
  block:
    - name: Stop Jenkins before plugin installation
      ansible.builtin.systemd_service:
        name: jenkins
        state: stopped

    - name: Download plugins and dependencies
      ansible.builtin.command:
        argv:
          - java
          - -jar
          - "{{ jenkins_plugin_manager_jar }}"
          - --war
          - "{{ jenkins_war_path }}"
          - --plugin-download-directory
          - "{{ jenkins_plugins_directory }}"
          - --plugin-file
          - "{{ jenkins_plugins_manifest }}"
      register: jenkins_plugin_installation
      changed_when: true

    - name: Configure plugin ownership
      ansible.builtin.file:
        path: "{{ jenkins_plugins_directory }}"
        state: directory
        owner: jenkins
        group: jenkins
        recurse: true

    - name: Create plugin installation marker
      ansible.builtin.copy:
        content: |
          Jenkins plugins installed by Ansible.
          Manifest checksum: {{ jenkins_plugin_manifest_result.checksum }}
        dest: "{{ jenkins_plugins_marker }}"
        owner: jenkins
        group: jenkins
        mode: "0644"

  always:
    - name: Ensure Jenkins is running
      ansible.builtin.systemd_service:
        name: jenkins
        state: started
        enabled: true

- name: Wait for Jenkins after plugin installation
  ansible.builtin.uri:
    url: http://127.0.0.1:8080/login
    method: GET
    status_code:
      - 200
      - 403
  register: jenkins_plugin_web_check
  retries: 30
  delay: 10
  until: jenkins_plugin_web_check.status in [200, 403]

- name: Check installed Jenkins plugins
  ansible.builtin.shell:
    cmd: >-
      set -o pipefail &&
      find {{ jenkins_plugins_directory }}
      -maxdepth 1
      \( -name '*.jpi' -o -name '*.hpi' \)
      -printf '%f\n' | sort
    executable: /bin/bash
  register: jenkins_installed_plugins
  changed_when: false

- name: Display plugin installation summary
  ansible.builtin.debug:
    msg:
      - "Jenkins is running."
      - "Required plugins were installed."
      - "Installed plugin files: {{ jenkins_installed_plugins.stdout_lines | length }}"
```

The `always` section starts Jenkins again even when the plugin installation reports an error.

### 5. Create the plugin playbook

```bash
nano playbooks/configure-jenkins-plugins.yml
```

Paste:

```yaml
---
- name: Configure Jenkins plugins
  hosts: service_jenkins
  become: true
  gather_facts: true

  vars_files:
    - "{{ playbook_dir }}/../group_vars/all.yml"

  pre_tasks:
    - name: Wait for Jenkins VM
      ansible.builtin.wait_for_connection:
        timeout: 180

  roles:
    - role: jenkins_plugins

  post_tasks:
    - name: Confirm Jenkins VM remains reachable
      ansible.builtin.ping:
```

### 6. Validate and run

```bash
yamllint roles/jenkins_plugins
yamllint playbooks/configure-jenkins-plugins.yml
```

```bash
ansible-playbook \
  playbooks/configure-jenkins-plugins.yml \
  --syntax-check
```

Install the plugins:

```bash
ansible-playbook \
  playbooks/configure-jenkins-plugins.yml \
  -v
```

Expected:

```text
PLAY RECAP
jenkins-vm : failed=0 unreachable=0
```

Confirm Jenkins:

```bash
curl -I https://jenkins.sokhensim.online/login
```

---

# Part B — Create secure integration credentials

The secret-token steps below are one-time operations. Do not paste any token into Git, `group_vars/all.yml`, the `Jenkinsfile`, or this conversation.

## 7. Generate a SonarQube analysis token

Open:

```text
https://sonar.sokhensim.online
```

Then:

```text
User menu
→ My Account
→ Security
→ Generate Tokens
```

Create:

```text
Name: jenkins-analysis
Type: User token
```

Copy the token immediately. SonarQube tokens are intended for analysis and Web API authentication without exposing the user’s password. ([SonarSource Docs][2])

## 8. Add the SonarQube token to Jenkins

Open:

```text
https://jenkins.sokhensim.online
```

Go to:

```text
Manage Jenkins
→ Credentials
→ System
→ Global credentials
→ Add Credentials
```

Use:

```text
Kind: Secret text
Secret: YOUR_SONARQUBE_TOKEN
ID: sonarqube-token
Description: SonarQube analysis token
```

## 9. Create a dedicated Nexus deployment user

Do not use the Nexus administrator for normal Pipeline builds.

Open:

```text
https://nexus.sokhensim.online
```

Go to:

```text
Settings
→ Security
→ Roles
→ Create role
```

Use:

```text
Role ID: jenkins-deploy-role
Role name: Jenkins deployment role
```

Add these privileges:

```text
nx-repository-view-docker-docker-hosted-browse
nx-repository-view-docker-docker-hosted-read
nx-repository-view-docker-docker-hosted-add
nx-repository-view-docker-docker-hosted-edit

nx-repository-view-helm-helm-hosted-browse
nx-repository-view-helm-helm-hosted-read
nx-repository-view-helm-helm-hosted-add
nx-repository-view-helm-helm-hosted-edit
```

Then create a user:

```text
Settings
→ Security
→ Users
→ Create local user
```

Use:

```text
User ID: jenkins-deploy
Status: Active
Role: jenkins-deploy-role
```

Generate a strong password and save it privately:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(32))'
```

Nexus Docker clients authenticate with `docker login` before pushing to a protected hosted repository. ([Sonatype Help][3])

## 10. Add Nexus credentials to Jenkins

In Jenkins global credentials, add:

```text
Kind: Username with password
Username: jenkins-deploy
Password: YOUR_NEXUS_DEPLOY_PASSWORD
ID: nexus-credentials
Description: Nexus Docker and Helm deployment account
```

## 11. Add GitLab credentials

For a private GitLab repository, create a GitLab access token.

For checkout only, use:

```text
read_repository
```

For full Jenkins integration, build statuses and API access, use:

```text
api
```

GitLab documents that `read_repository` permits Git-over-HTTP reads, while `api` provides API read/write access within the token’s scope. ([GitLab Docs][4])

Add the credential to Jenkins:

```text
Kind: Username with password
Username: YOUR_GITLAB_USERNAME
Password: YOUR_GITLAB_TOKEN
ID: gitlab-credentials
Description: GitLab repository access
```

---

# Part C — Connect Jenkins to SonarQube

## 12. Configure the SonarQube server in Jenkins

Go to:

```text
Manage Jenkins
→ System
→ SonarQube installations
```

Add:

```text
Name: SonarQube
Server URL: https://sonar.sokhensim.online
Server authentication token: sonarqube-token
```

Keep the name exactly:

```text
SonarQube
```

The Pipeline will reference that name.

Save the configuration.

## 13. Configure the SonarQube webhook

In SonarQube, go to:

```text
Administration
→ Configuration
→ Webhooks
→ Create
```

Use:

```text
Name: Jenkins
URL: https://jenkins.sokhensim.online/sonarqube-webhook/
```

Keep the final `/`.

The webhook is required for Jenkins’ `waitForQualityGate` step to receive the analysis result and continue or stop the Pipeline. ([SonarSource Docs][5])

---

# Part D — Add the Pipeline to your GitLab project

## 14. Add `sonar-project.properties`

In the root of your application repository, create:

```bash
nano sonar-project.properties
```

Paste:

```properties
sonar.projectKey=devops-final-demo
sonar.projectName=DevOps Final Demo
sonar.sourceEncoding=UTF-8

sonar.sources=.
sonar.exclusions=\
**/node_modules/**,\
**/.git/**,\
**/.sonar/**,\
**/.scannerwork/**,\
**/coverage/**
```

## 15. Ensure your project has a Dockerfile

Example for a Node.js application:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

Change this Dockerfile when your project uses another language.

## 16. Create the `Jenkinsfile`

Create:

```bash
nano Jenkinsfile
```

Paste:

```groovy
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        REGISTRY = 'registry.sokhensim.online'
        IMAGE_NAME = 'devops-final-demo'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh '''
                    set -eu

                    if [ -f package-lock.json ]; then
                      docker run --rm \
                        -v "$WORKSPACE:/app" \
                        -w /app \
                        node:22-alpine \
                        sh -c "npm ci && npm test"
                    else
                      echo "No package-lock.json found."
                      echo "Replace this stage with your project test command."
                    fi
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        set -eu

                        mkdir -p "$WORKSPACE/.sonar"

                        docker run --rm \
                          --user "$(id -u):$(id -g)" \
                          -e SONAR_HOST_URL="$SONAR_HOST_URL" \
                          -e SONAR_TOKEN="$SONAR_AUTH_TOKEN" \
                          -e SONAR_USER_HOME=/tmp/.sonar \
                          -v "$WORKSPACE:/usr/src" \
                          -v "$WORKSPACE/.sonar:/tmp/.sonar" \
                          sonarsource/sonar-scanner-cli
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -eu

                    docker build \
                      -t "$REGISTRY/$IMAGE_NAME:$IMAGE_TAG" \
                      -t "$REGISTRY/$IMAGE_NAME:latest" \
                      .
                '''
            }
        }

        stage('Push Image to Nexus') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-credentials',
                        usernameVariable: 'NEXUS_USER',
                        passwordVariable: 'NEXUS_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -eu

                        echo "$NEXUS_PASSWORD" |
                          docker login "$REGISTRY" \
                            --username "$NEXUS_USER" \
                            --password-stdin

                        docker push "$REGISTRY/$IMAGE_NAME:$IMAGE_TAG"
                        docker push "$REGISTRY/$IMAGE_NAME:latest"

                        docker logout "$REGISTRY"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''
                docker logout "$REGISTRY" >/dev/null 2>&1 || true
                docker image rm \
                  "$REGISTRY/$IMAGE_NAME:$IMAGE_TAG" \
                  "$REGISTRY/$IMAGE_NAME:latest" \
                  >/dev/null 2>&1 || true
            '''

            cleanWs()
        }

        success {
            echo 'Pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Review the failed stage.'
        }
    }
}
```

`withSonarQubeEnv` provides `SONAR_HOST_URL` and `SONAR_AUTH_TOKEN`. The official scanner image accepts the corresponding `SONAR_HOST_URL` and `SONAR_TOKEN` variables. ([SonarSource Docs][6])

Docker images must be tagged with the private registry hostname before they can be pushed to that registry. ([Docker Documentation][7])

## 17. Commit the Pipeline files

```bash
git add Jenkinsfile Dockerfile sonar-project.properties
git commit -m "Add Jenkins CI/CD pipeline"
git push origin main
```

---

# Part E — Create the Jenkins Pipeline job

## 18. Create the job

In Jenkins:

```text
New Item
```

Use:

```text
Item name: devops-final-pipeline
Type: Pipeline
```

Under **Pipeline**:

```text
Definition: Pipeline script from SCM
SCM: Git
Repository URL: YOUR_GITLAB_REPOSITORY_URL
Credentials: gitlab-credentials
Branch Specifier: */main
Script Path: Jenkinsfile
```

Save.

## 19. Run the first build

Click:

```text
Build Now
```

The expected stage order is:

```text
Checkout
Test
SonarQube Analysis
Quality Gate
Build Docker Image
Push Image to Nexus
```

---

# Part F — Verify the integration

## 20. Verify SonarQube

Open:

```text
https://sonar.sokhensim.online
```

Confirm that this project exists:

```text
DevOps Final Demo
```

Check:

```text
Analysis completed
Quality Gate displayed
Issues and metrics visible
```

## 21. Verify the Docker image in Nexus

Open:

```text
https://nexus.sokhensim.online
```

Go to:

```text
Browse
→ docker-hosted
```

You should see:

```text
devops-final-demo
├── BUILD_NUMBER
└── latest
```

## 22. Verify the registry directly

From a machine with Docker:

```bash
docker login registry.sokhensim.online
```

Then:

```bash
docker pull registry.sokhensim.online/devops-final-demo:latest
```

## 23. Verify Jenkins’ installed plugins

```bash
ansible service_jenkins \
  --become \
  -m ansible.builtin.shell \
  -a "ls /var/lib/jenkins/plugins | grep -E 'workflow|gitlab|docker-workflow|sonar|credentials'"
```

---

## Phase 10 completion checklist

```text
✓ Required Jenkins plugins installed with Ansible
✓ SonarQube token stored in Jenkins Credentials
✓ Dedicated Nexus deployment user created
✓ Nexus credentials stored in Jenkins
✓ GitLab credentials stored in Jenkins
✓ Jenkins connected to SonarQube
✓ SonarQube webhook connected to Jenkins
✓ Jenkinsfile stored in GitLab
✓ Tests execute in the Pipeline
✓ SonarQube analysis completes
✓ Quality Gate controls the Pipeline
✓ Docker image builds successfully
✓ Docker image is pushed to Nexus
```

The next phase is **Phase 11 — create the Ansible reset/destroy playbook that safely removes the three VMs and all Google Cloud infrastructure**.

[1]: https://github.com/jenkinsci/plugin-installation-manager-tool/releases?utm_source=chatgpt.com "Releases · jenkinsci/plugin-installation-manager-tool"
[2]: https://docs.sonarsource.com/sonarqube-server/2025.6/extension-guide/web-api?utm_source=chatgpt.com "Web API | SonarQube Server 2025.6"
[3]: https://help.sonatype.com/en/docker-authentication.html?utm_source=chatgpt.com "Docker Authentication"
[4]: https://docs.gitlab.com/security/tokens/access_token_scopes/?utm_source=chatgpt.com "Access token scopes | GitLab Docs"
[5]: https://docs.sonarsource.com/sonarqube-server/2025.6/analyzing-source-code/ci-integration/jenkins-integration/pipeline-pause?utm_source=chatgpt.com "Setting up a pipeline pause | SonarQube Server 2025.6 | Sonar Documentation"
[6]: https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner?utm_source=chatgpt.com "SonarScanner CLI | Sonar Documentation"
[7]: https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/?utm_source=chatgpt.com "Build, tag, and publish an image | Docker Docs"
