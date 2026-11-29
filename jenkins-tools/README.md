# Jenkins CI stack on Kubernetes

Run one Ansible playbook on the machine that has your cluster kubeconfig. It provisions SonarQube Community with a two-instance CloudNativePG database, standalone Nexus Repository with a PVC, Harbor with persistent storage, and Jenkins with Kubernetes build agents. The playbook creates the upstream service identities before starting Jenkins, then registers the SonarQube quality gate callback. Pipelines can use ordinary Jenkins steps directly.

## Run

Use a fresh installation, or rerun an installation created with this bundle. The defaults use namespaces `cnpg-system`, `sonar`, `nexus`, `harbor`, and `jenkins`. If the prototype is already running, choose unused application namespaces in config.yml for a parallel installation. The playbook does not migrate your old databases, jobs, PVCs or Helm releases. If CloudNativePG is already installed and watches the new namespace, set `install_cnpg_operator: false`.

Prerequisites on the control host are Linux, Python 3.10+, Helm 3 and kubectl. The kubeconfig principal must be able to install charts, CRDs, namespaces and RBAC, manage Secrets and PVC-backed workloads, forward service ports, and read the initial Nexus password from its pod. The cluster needs working DNS, dynamic storage, capacity for the databases and four services, internet access for images/plugins/tool installers, and nodes configured for SonarQube Elasticsearch (or permission for the chart's sysctl init container). Use a single playbook run at a time per installation.

```bash
unzip jenkins-tools.zip
cd jenkins-tools
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
kubectl config current-context
kubectl get storageclass
# Edit config.yml to choose namespaces, chart versions and storage_class.
ansible-playbook -i localhost, site.yml --syntax-check
ansible-playbook -i localhost, site.yml
```

The bootstrap uses kubectl and the same Python interpreter that runs ansible-playbook. You can use your existing Ansible virtual environment if it contains requests. For RKE2 with a kubeconfig outside the default path, export KUBECONFIG before the commands above. Empty storage_class selects the cluster default. Each chart version and the Nexus image are set in config.yml. Jenkins resolves additional plugins at install time.

## Credentials and tools

| Jenkins ID | Created by the playbook | Pipeline use |
| --- | --- | --- |
| sonarqube-token | SonarQube user token for jenkins-scanner with analysis and project creation permissions | withSonarQubeEnv('sonar-server') |
| sonar-webhook | Generated signing secret shared with the SonarQube webhook | waitForQualityGate with webhookSecretId |
| nexus-credentials | jenkins-publisher with browse/read/add/edit for the two Maven hosted repositories | Maven server credential mapping or withCredentials |
| harbor-credentials | Robot account with pull/push in the private ci project | usernamePassword binding |
| github-credentials | Optional GitHub username and supplied PAT | Git checkout over HTTPS |

To import an existing GitHub PAT, set CI_GITHUB_USERNAME and CI_GITHUB_PAT in the shell before running the playbook. For interactive input use `read -rsp 'GitHub PAT: ' CI_GITHUB_PAT; echo; export CI_GITHUB_PAT`. An omitted PAT leaves an existing import in place. Credentials for external accounts require a credential issued by their provider.

Git (Default), Maven (maven3), SonarScanner CLI (SonarScanner), and global Maven settings (nexus-config) are configured in Jenkins. Python 3.11 and Node 22 are available through the python and node containers on the default Kubernetes agent. Java is supplied by the inbound agent image. Maven and SonarScanner download on first use. For a different Node version, edit the agent image tag in values/jenkins.yml.j2.

The managed Maven settings inject credentials for server IDs maven-releases and maven-snapshots. A Maven project's distributionManagement must use the same IDs and the matching URLs under http://nexus.nexus.svc:8081/repository/ (adjust for your namespace). Use the managed settings explicitly for shell-based Maven commands. The Harbor registry is http://harbor.harbor.svc with default project ci. A container push requires an image builder that can resolve and reach this registry. The internal lab endpoint uses HTTP, so the builder must support a per-registry HTTP setting. For external access, configure TLS, routable DNS and Harbor externalURL together.

## Try it in a Pipeline job

This smoke pipeline creates a small SonarQube project named ci-stack-smoke and checks tool installation, agent containers, managed settings, scanner authentication and the signed callback. The quality gate result is printed so a policy failure can be distinguished from a connection failure. The playbook provisions the platform independently of this optional job.

```groovy
pipeline {
  agent any
  tools { maven 'maven3' }
  stages {
    stage('Tools') {
      steps {
        sh 'git --version && java -version && mvn --version'
        container('python') { sh 'python --version' }
        container('node') { sh 'node --version' }
        configFileProvider([configFile(fileId: 'nexus-config', variable: 'MAVEN_SETTINGS')]) {
          sh 'test -s "$MAVEN_SETTINGS"'
        }
      }
    }
    stage('Analyze') {
      steps {
        writeFile file: 'hello.py', text: 'print("hello")'
        script {
          def scanner = tool 'SonarScanner'
          withEnv(["SCANNER_HOME=${scanner}"]) {
            withSonarQubeEnv('sonar-server') {
              sh '"$SCANNER_HOME/bin/sonar-scanner" -Dsonar.projectKey=ci-stack-smoke -Dsonar.sources=. -Dsonar.inclusions=hello.py'
            }
          }
        }
      }
    }
    stage('Quality gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') {
          script {
            def gate = waitForQualityGate(webhookSecretId: 'sonar-webhook')
            echo "Quality gate: ${gate.status}"
          }
        }
      }
    }
  }
}
```

## Access and recovery

With the default namespace, run `kubectl -n jenkins port-forward svc/jenkins 8080:8080` and open http://localhost:8080. The admin login is admin. To retrieve the generated password privately:

```bash
kubectl -n jenkins get secret ci-admin -o jsonpath='{.data.password}' | base64 -d; echo
```

All four services use ClusterIP in this lab profile. Other local forwards are `kubectl -n sonar port-forward svc/sonarqube 9000:9000`, `kubectl -n nexus port-forward svc/nexus 8081:8081` and `kubectl -n harbor port-forward svc/harbor 8082:80` (Harbor UI). In-cluster service DNS is used by Jenkins, agents and the webhook.

A repeat run reuses bootstrap passwords, the valid scanner token and the stored robot secret. Preserve the ci-bootstrap Secrets in the service namespaces, ci-admin and ci-integrations in the Jenkins namespace, and the application volumes together. If a run is interrupted between token/robot creation and Secret persistence, rerun the playbook. It can reissue its own named token or recover the owned robot secret. A manual password rotation in a service must also be reconciled with its owning Secret. Global Jenkins credentials should be used only by trusted jobs with appropriate Jenkins access. Restrict Kubernetes Secret access and use encryption at rest.

If a Helm wait times out, check `kubectl -n <namespace> get pods,pvc,events` and the affected pod or init-container logs, then rerun. If app bootstrap fails, the error identifies the service operation. The final play verifies Jenkins credential IDs and active plugins and installs the signed webhook. A full build and quality gate round trip requires running the smoke job above.
