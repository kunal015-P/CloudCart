# CloudCart Project — End-to-End AWS Deployment Guide

CloudCart is a microservices-based e-commerce application deployed on AWS EC2 using Docker, Jenkins, SonarQube, Kubernetes (K3s), Argo CD, Prometheus and Grafana.

**GitHub repository:** https://github.com/kunal015-P/CloudCart  
**Docker Hub:** https://hub.docker.com/u/kunal161

This guide follows the deployment in execution order. Run each command on the EC2 instance mentioned in that step. Replace every placeholder such as `<EC2_PUBLIC_IP>` with your actual value.

---

## CloudCart deployment workflow

The diagram below shows how a code change moves from GitHub through CI/CD and into the Kubernetes cluster.

```mermaid
flowchart TD
    A[Developer] -->|Push to main| B[GitHub Repository]
    B -->|GitHub webhook| C[Jenkins on CI EC2]

    subgraph CI["CI EC2 Instance"]
        C --> D[Checkout source]
        D --> E[Validate Docker Compose]
        E --> F[Build six Docker images]
        F --> G[Start CI application]
        G --> H[Integration tests]
        H --> I[SonarQube analysis and quality gate]
        I --> J[Tag images with Git commit SHA]
        J --> K[Push images to Docker Hub]
        K --> L[Update kubernetes/apps.yaml]
    end

    L -->|Push GitOps commit| B
    B -->|Watch main / kubernetes| M[Argo CD]

    subgraph K8S["Kubernetes EC2 Instance — K3s"]
        M -->|Automated sync| N[Kubernetes workloads]
        N --> O[CloudCart microservices]
        P[PostgreSQL StatefulSet]
        Q[Redis StatefulSet]
        R[Traefik Ingress] --> O
    end

    S[Node Exporter and kube-state-metrics] --> T[Prometheus]
    T --> U[Grafana dashboards]
    O -.->|If application metrics are instrumented| T
```

### Workflow explanation

1. **Source control:** A developer pushes application changes to the GitHub `main` branch.
2. **CI trigger:** The GitHub webhook triggers Jenkins on the CI EC2 instance.
3. **Build and test:** Jenkins checks out the source, validates the Compose configuration, builds the six images, starts the CI application and runs integration tests.
4. **Code quality:** Jenkins runs SonarQube analysis and checks the configured quality gate.
5. **Image publishing:** Jenkins tags the images with the Git commit SHA and pushes them to Docker Hub.
6. **GitOps update:** Jenkins updates the image tags in `kubernetes/apps.yaml` and pushes the manifest change to GitHub.
7. **Continuous deployment:** Argo CD watches the repository's `main` branch and `kubernetes/` directory. It detects the manifest update and synchronizes the K3s cluster.
8. **Application rollout:** Kubernetes deploys the updated CloudCart workloads. PostgreSQL and Redis run as StatefulSets with persistent volumes.
9. **Monitoring:** Prometheus collects available Kubernetes and node metrics. Grafana displays dashboards. Application-level metrics require service instrumentation and scrape configuration.

### Infrastructure responsibilities

| CI EC2 instance | Kubernetes EC2 instance |
|---|---|
| Jenkins | K3s |
| Docker, Compose and Buildx | CloudCart microservices |
| SonarQube | PostgreSQL and Redis |
| Builds and publishes images to Docker Hub | Argo CD |
| Updates Kubernetes manifests in GitHub | Prometheus and Grafana |

## 1. Create the EC2 instances

Create two EC2 instances using **Amazon Linux 2023**. Place them in the same AWS Region and VPC.

| Instance | Purpose | Suggested starting size |
|---|---|---|
| CloudCart-CI | Docker, Jenkins, SonarQube and pipeline execution | 2 vCPU, 8 GB RAM |
| CloudCart-K8s | K3s, CloudCart, Argo CD and monitoring | 2 vCPU, 8 GB RAM |

Use a 30 GB root disk as a starting point and increase it if your images, logs or monitoring data require more space.

### Security Group rules

**CloudCart-CI instance**

| Port | Purpose | Source |
|---:|---|---|
| 22 | SSH | Your public IP |
| 8080 | Jenkins | Your public IP and the planned GitHub webhook access |
| 9000 | SonarQube | Your public IP / trusted access only |

**CloudCart-K8s instance**

| Port | Purpose | Source |
|---:|---|---|
| 22 | SSH | Your public IP |
| 80 | CloudCart website | Your intended users |
| 3001 | Temporary Grafana access, if used | Your public IP only |

Do not expose Kubernetes API port `6443` publicly. Prefer SSH tunnels for Argo CD and Grafana rather than opening their administrative interfaces to the internet.

---

## 2. Install the required tools

### Tools required on your workstation

Install:
- Git
- An SSH client
- A web browser
- A code editor such as Visual Studio Code

### Tools required on CloudCart-CI

Install:
- Docker Engine and Docker CLI
- Docker Compose v2
- Docker Buildx
- Java version supported by your Jenkins LTS release
- Jenkins LTS
- Git
- SonarQube Community Edition (Docker container)
- SonarScanner (configured in Jenkins)

### Tools required on CloudCart-K8s

Install:
- Git
- K3s
- Helm 3
- `kubectl` (provided through K3s)
- `curl`, `tar` and `base64`

---

## 3. Connect to the CloudCart-CI instance

From your workstation terminal:

```bash
ssh -i /path/to/your-key.pem ec2-user@<CI_EC2_PUBLIC_IP>
```

Update the system:

```bash
sudo dnf update -y
```

Install useful utilities:

```bash
sudo dnf install -y git curl wget unzip tar jq
```

Install and start Docker Engine using the current Docker instructions for Amazon Linux 2023. After installation, run:

```bash
sudo systemctl enable --now docker
sudo systemctl status docker
```

Allow the EC2 user to run Docker:

```bash
sudo usermod -aG docker ec2-user
```

Log out and reconnect so the new group membership is applied. Then verify:

```bash
docker --version
docker compose version
```

Install Docker Buildx for the EC2 architecture using the official Docker Buildx release instructions. Ensure the plugin is executable and available to the Docker CLI. Verify:

```bash
docker buildx version
```

> Jenkins also needs Docker access. The Jenkins installation and permissions are configured in Section 7.

---

## 4. Clone CloudCart and prepare the application

On the CloudCart-CI instance:

```bash
git clone https://github.com/kunal015-P/CloudCart.git
cd CloudCart
cd cloudcart-app
```

Check the project files:

```bash
ls -la
```

If the repository contains an example environment file, copy it:

```bash
cp .env.example .env
```

Edit the environment file:

```bash
nano .env
```

Replace the example values with your own values, especially database passwords, JWT secrets and any required API keys. Use the variable names already defined in `.env.example` and the Compose configuration. Do not commit `.env` to GitHub.

Save and exit Nano with `Ctrl+O`, `Enter`, then `Ctrl+X`.

Create and activate a Python virtual environment for test dependencies:

```bash
python3 -m venv .venv-test
source .venv-test/bin/activate
```

Upgrade pip and install the test requirements:

```bash
python -m pip install --upgrade pip
pip install -r tests/requirements-test.txt
```

Validate the Docker Compose configuration:

```bash
docker compose config
```

Build and start CloudCart:

```bash
docker compose up --build -d
```

Check the running containers:

```bash
docker ps
docker compose ps
```

View application logs if required:

```bash
docker compose logs --tail=100
```

Open the application in your browser:

```text
http://<CI_EC2_PUBLIC_IP>
```

Use the host port published by the Compose file if it is not port 80. Make sure the EC2 Security Group allows that port from your IP.

---

## 5. Verify orders in PostgreSQL

To inspect orders created through the application, run this command from the directory containing the CloudCart Compose file:

```bash
docker compose exec postgres psql -U cloudcart -d cloudcart
```

Inside the PostgreSQL prompt, list the tables:

```sql
\dt
```

Inspect the orders table:

```sql
\d orders
```

View orders:

```sql
SELECT * FROM orders;
```

View order items:

```sql
SELECT * FROM order_items;
```

Exit PostgreSQL:

```sql
\q
```

The database service name, database name and username above match the project's configured Compose setup. If you have changed them in `.env` or Compose, use your configured values.

---

## 6. Run the application tests

Keep the virtual environment active in the `cloudcart-app` directory:

```bash
source .venv-test/bin/activate
```

Run integration tests:

```bash
pytest -c tests/pytest.ini -m integration tests/
```

Run end-to-end tests:

```bash
pytest -c tests/pytest.ini -m e2e tests/
```

> E2E tests can create orders and modify application/database data. Run them only against a disposable test environment.

When finished:

```bash
deactivate
```

---

## 7. Install and configure Jenkins

Before Jenkins starts its pipeline, stop the manually started Compose application to avoid port and resource conflicts:

```bash
docker compose down
```

Install a Java version supported by your Jenkins LTS release. Then install Jenkins LTS by following the official Jenkins installation instructions for Amazon Linux/RHEL-compatible systems.

Enable and start Jenkins:

```bash
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```

Get the initial administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open Jenkins:

```text
http://<CI_EC2_PUBLIC_IP>:8080
```

Complete the setup wizard and create your Jenkins administrator account.

### 7.1 Allow Jenkins to use Docker

Run:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Verify Docker access for Jenkins:

```bash
sudo -u jenkins docker version
```

If the command fails, check Docker status and confirm that Jenkins has restarted after being added to the Docker group.

### 7.2 Install Jenkins plugins

In Jenkins, go to:

**Manage Jenkins → Plugins → Available plugins**

Install or verify these plugins:

- Pipeline
- Git
- GitHub integration / GitHub hook trigger for GITScm polling
- Credentials Binding
- SonarQube Scanner for Jenkins
- Docker Pipeline, if used by the Jenkinsfile

### 7.3 Install and configure SonarQube

Create persistent Docker volumes:

```bash
docker volume create sonarqube_data
docker volume create sonarqube_logs
docker volume create sonarqube_extensions
```

Start SonarQube Community Edition:

```bash
docker run -d \
  --name sonarqube \
  --restart unless-stopped \
  -p 9000:9000 \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_logs:/opt/sonarqube/logs \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  sonarqube:community
```

Check the container:

```bash
docker ps
docker logs -f sonarqube
```

Open:

```text
http://<CI_EC2_PUBLIC_IP>:9000
```

Sign in, change the default administrator password, create a project and generate a SonarQube analysis token. Keep the token private.

> The container setup is for this portfolio/demo environment. For production SonarQube, configure a supported external database and follow the official production requirements.

### 7.4 Configure SonarQube in Jenkins

In Jenkins, open:

**Manage Jenkins → Tools**

Configure SonarScanner with the installation name:

```text
SonarScanner
```

Then open:

**Manage Jenkins → System → SonarQube servers**

Add a server with:

```text
Name: SonarQube-Server
Server URL: http://<CI_PRIVATE_IP>:9000
```

Select the Jenkins credential containing the SonarQube token and save.

---

## 8. Add credentials in Jenkins

Open:

**Manage Jenkins → Credentials → System → Global credentials → Add Credentials**

Create the following credentials. The IDs must match the Jenkinsfile.

| Credential ID | Type | Value |
|---|---|---|
| `dockerhub-credentials` | Username with password | Docker Hub username `kunal161`; password field contains a Docker Hub access token |
| `sonarqube-token` | Secret text | SonarQube analysis token |
| `github-credentials` | Username with password | GitHub username and fine-grained PAT |

The GitHub PAT must have repository **Contents: Read and write** permission for the CloudCart repository so Jenkins can push the GitOps manifest update.

Never add these credentials directly to the Jenkinsfile or Git repository.

---

## 9. Create the Jenkins pipeline job

On the Jenkins dashboard:

1. Click **New Item**.
2. Enter the pipeline name:

   ```text
   CloudCart-CI-CD
   ```

3. Select **Pipeline** and click **OK**.
4. Scroll to the **Pipeline** section.
5. Select **Pipeline script from SCM**.
6. Set SCM to **Git**.
7. Enter the repository URL:

   ```text
   https://github.com/kunal015-P/CloudCart.git
   ```

8. Set the branch:

   ```text
   */main
   ```

9. Set the Script Path:

   ```text
   cloudcart-app/Jenkinsfile
   ```

10. Click **Save**.

Click **Build Now** for the first run, or **Build with Parameters** if the job exposes the `RUN_E2E` parameter. Keep `RUN_E2E` disabled for the normal CI run.

Open **Console Output** and verify each stage.

---

## 10. Configure the GitHub webhook

In GitHub, open:

**CloudCart repository → Settings → Webhooks → Add webhook**

Enter:

```text
Payload URL: http://<CI_EC2_PUBLIC_IP>:8080/github-webhook/
Content type: application/json
```

Select push events and save the webhook.

In Jenkins, open the `CloudCart-CI-CD` job configuration and enable:

```text
GitHub hook trigger for GITScm polling
```

Save the job.

The Jenkinsfile includes a safeguard to skip a full pipeline run when the checked-out commit message starts with `Deploy CloudCart images`. Jenkins creates this commit when it updates the Kubernetes image tags. The safeguard prevents a GitOps commit from starting another full build/deploy cycle.

---

## 11. Connect to the Kubernetes EC2 instance

From your workstation:

```bash
ssh -i /path/to/your-key.pem ec2-user@<KUBERNETES_EC2_PUBLIC_IP>
```

Update the system and install utilities:

```bash
sudo dnf update -y
sudo dnf install -y git curl tar
```

Install K3s:

```bash
curl -sfL https://get.k3s.io | sh -
```

Check K3s:

```bash
sudo systemctl status k3s
sudo k3s kubectl get nodes -o wide
```

### 11.1 Configure kubectl for ec2-user

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown "$(id -u):$(id -g)" ~/.kube/config
chmod 600 ~/.kube/config
```

Set the kubeconfig environment variable:

```bash
echo 'export KUBECONFIG=$HOME/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

Verify cluster access:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get storageclass
```

The default K3s `local-path` StorageClass is used for the project's database and cache PVCs. Keep the kubeconfig private because it grants administrative access to the cluster.

### 11.2 Install Helm 3

Install Helm 3 using the official Helm installation instructions for Linux, then verify:

```bash
helm version
```

---

## 12. Clone CloudCart on the Kubernetes instance

```bash
git clone https://github.com/kunal015-P/CloudCart.git
cd CloudCart
```

Check the Kubernetes manifests:

```bash
ls -R kubernetes
```

Create the namespace and apply the ConfigMap:

```bash
kubectl apply -f kubernetes/namespace.yaml
kubectl apply -f kubernetes/config.yaml
```

Verify:

```bash
kubectl get namespace cloudcart
kubectl get configmap -n cloudcart
```

---

## 13. Create Kubernetes application secrets

The application expects a Kubernetes Secret named `cloudcart-secrets`. Create it directly in the cluster; do not put real values in Git.

Generate random values:

```bash
openssl rand -hex 32
openssl rand -hex 32
```

Create the Secret, replacing the placeholders with the values you generated and the database URL expected by your service configuration:

```bash
kubectl create secret generic cloudcart-secrets \
  -n cloudcart \
  --from-literal=POSTGRES_PASSWORD='<YOUR_POSTGRES_PASSWORD>' \
  --from-literal=DATABASE_URL='<YOUR_POSTGRES_DATABASE_URL>' \
  --from-literal=JWT_SECRET='<YOUR_LONG_RANDOM_JWT_SECRET>'
```

The database URL should use the Kubernetes PostgreSQL Service hostname `postgres` and port `5432`, with the database credentials configured for the project.

Verify that the Secret exists without printing its values:

```bash
kubectl get secret cloudcart-secrets -n cloudcart
```

---

## 14. Deploy PostgreSQL and Redis on Kubernetes

Apply PostgreSQL manifests:

```bash
kubectl apply -f kubernetes/postgres/
```

Apply Redis manifests:

```bash
kubectl apply -f kubernetes/redis/
```

Check pods and persistent volumes:

```bash
kubectl get pods -n cloudcart
kubectl get pvc -n cloudcart
kubectl get svc -n cloudcart
```

Wait for the StatefulSets:

```bash
kubectl rollout status statefulset/postgres -n cloudcart
kubectl rollout status statefulset/redis -n cloudcart
```

Both database services should be ready before the application services start.

---

## 15. Install Argo CD

Create the Argo CD namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
```

Check the pods:

```bash
kubectl get pods -n argocd
```

Wait for the Argo CD server:

```bash
kubectl rollout status deployment/argocd-server -n argocd
```

### 15.1 Access the Argo CD dashboard

On the Kubernetes EC2 terminal, run:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Keep this command running.

Open a second terminal on your workstation and create an SSH tunnel:

```bash
ssh -i /path/to/your-key.pem \
  -L 8080:127.0.0.1:8080 \
  ec2-user@<KUBERNETES_EC2_PUBLIC_IP>
```

Open the dashboard:

```text
https://localhost:8080
```

Get the initial admin password on the Kubernetes EC2 terminal:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
echo
```

Sign in with username `admin`, then change the initial password.

### 15.2 Apply the CloudCart Argo CD Application

From the CloudCart repository root on the Kubernetes EC2 instance:

```bash
kubectl apply -f kubernetes/argocd/cloudcart-application.yaml
```

Check the Application:

```bash
kubectl get applications -n argocd
```

The Application is configured to watch the CloudCart GitHub repository, branch `main`, and directory `kubernetes`. Automated sync, prune and self-heal are enabled.

Open the Argo CD dashboard and confirm that the `cloudcart` application becomes **Synced** and **Healthy**.

---

## 16. Deploy CloudCart to Kubernetes

The Jenkins pipeline builds and pushes the six Docker images, then updates the image tags in `kubernetes/apps.yaml`. Argo CD detects the Git change and deploys the updated manifests.

For a manual initial deployment, after the database, cache, namespace and Secret are ready, apply:

```bash
kubectl apply -f kubernetes/apps.yaml
kubectl apply -f kubernetes/ingress.yml
```

When Argo CD is managing the application, make future changes in Git and let Argo CD sync them.

Check the deployments and pods:

```bash
kubectl get deployments -n cloudcart
kubectl get pods -n cloudcart -o wide
kubectl get services -n cloudcart
kubectl get ingress -n cloudcart
```

Wait for each application deployment:

```bash
kubectl rollout status deployment/user-service -n cloudcart
kubectl rollout status deployment/product-service -n cloudcart
kubectl rollout status deployment/cart-service -n cloudcart
kubectl rollout status deployment/order-service -n cloudcart
kubectl rollout status deployment/ai-service -n cloudcart
kubectl rollout status deployment/frontend -n cloudcart
```

Open the website:

```text
http://<KUBERNETES_EC2_PUBLIC_IP>
```

The Kubernetes EC2 Security Group must allow inbound TCP port `80`.

---

## 17. Install Prometheus and Grafana

Monitoring runs on the Kubernetes EC2 instance in the `monitoring` namespace.

Add the Prometheus Community Helm repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Create the values file:

```bash
nano monitoring-values.yaml
```

Add the following configuration. Replace the Grafana password with a strong unique password. Keep this file private if it contains a real password.

```yaml
grafana:
  enabled: true
  adminPassword: "REPLACE_WITH_A_STRONG_PASSWORD"
  persistence:
    enabled: true
    type: pvc
    storageClassName: local-path
    size: 2Gi
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

prometheus:
  enabled: true
  prometheusSpec:
    retention: 7d
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 8Gi
    resources:
      requests:
        cpu: 250m
        memory: 768Mi
      limits:
        cpu: "1"
        memory: 1536Mi

alertmanager:
  enabled: true
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 2Gi
    resources:
      requests:
        cpu: 50m
        memory: 128Mi
      limits:
        cpu: 250m
        memory: 256Mi
```

Save and exit Nano.

Create the monitoring namespace:

```bash
kubectl create namespace monitoring
```

Install the stack:

```bash
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f monitoring-values.yaml
```

Check pods, services and PVCs:

```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
kubectl get pvc -n monitoring
```

Wait until the monitoring pods are ready.

### 17.1 Open Grafana

On the Kubernetes EC2 terminal, run:

```bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3001:80
```

Keep the command running. From your workstation, create an SSH tunnel:

```bash
ssh -i /path/to/your-key.pem \
  -L 3001:127.0.0.1:3001 \
  ec2-user@<KUBERNETES_EC2_PUBLIC_IP>
```

Open:

```text
http://localhost:3001
```

Sign in with username `admin` and the password set in `monitoring-values.yaml`.

Grafana includes Kubernetes dashboards for node and pod resource usage, workload health and other cluster metrics. Prometheus collects Kubernetes/node metrics by default. CloudCart-specific HTTP metrics require instrumentation and scrape configuration in the application services.

---

## 18. Verify the complete CI/CD and GitOps workflow

After the initial setup, push a code change to GitHub:

```bash
git add .
git commit -m "Update CloudCart application"
git push origin main
```

Expected flow:

1. GitHub webhook triggers Jenkins.
2. Jenkins checks out the latest commit.
3. Jenkins validates the Compose configuration.
4. Jenkins builds the six Docker images.
5. Jenkins starts and verifies the CI application.
6. Jenkins runs integration tests and optional E2E tests.
7. Jenkins runs SonarQube analysis and checks the quality gate.
8. Jenkins pushes SHA-tagged images and `latest` tags to Docker Hub.
9. Jenkins updates `kubernetes/apps.yaml` with the new image tags and pushes a GitOps commit.
10. Argo CD detects the GitOps commit.
11. Argo CD syncs the Kubernetes manifests.
12. Kubernetes rolls out the updated CloudCart pods.

Check Jenkins Console Output, Argo CD Application status and Kubernetes pod status to confirm the release.

---

## 19. Useful operational commands

### Check CloudCart resources

```bash
kubectl get all -n cloudcart
kubectl get pods -n cloudcart -o wide
kubectl get pvc -n cloudcart
kubectl get ingress -n cloudcart
```

### View application logs

```bash
kubectl logs deployment/frontend -n cloudcart --tail=100
kubectl logs deployment/user-service -n cloudcart --tail=100
kubectl logs deployment/product-service -n cloudcart --tail=100
kubectl logs deployment/cart-service -n cloudcart --tail=100
kubectl logs deployment/order-service -n cloudcart --tail=100
kubectl logs deployment/ai-service -n cloudcart --tail=100
```

### Check Argo CD

```bash
kubectl get applications -n argocd
kubectl describe application cloudcart -n argocd
```

Request a hard refresh:

```bash
kubectl annotate application cloudcart -n argocd \
  argocd.argoproj.io/refresh=hard --overwrite
```

### Check monitoring

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
kubectl get pvc -n monitoring
```

---

## 20. Cleanup and cost control

To remove the monitoring release:

```bash
helm uninstall monitoring -n monitoring
```

Check for remaining PVCs:

```bash
kubectl get pvc -n monitoring
```

Delete PVCs only if you intentionally want to delete the monitoring data.

To remove CloudCart and its namespace (destructive):

```bash
kubectl delete namespace cloudcart
```

To remove Argo CD (only if no longer required):

```bash
kubectl delete namespace argocd
```

Before stopping or terminating EC2 instances:
1. Back up any database or monitoring data you want to retain.
2. Check whether the root EBS volume is configured for deletion on termination.
3. Review unattached EBS volumes, snapshots and Elastic IPs.
4. Remember that GitHub and Docker Hub resources are separate and are not removed by terminating EC2.
5. Check the AWS Billing dashboard.

Stopping an EC2 instance may still incur EBS storage charges. Terminating an instance can delete its root volume depending on its delete-on-termination setting.

---

## Important notes

- This is a portfolio/learning deployment, not a production high-availability architecture.
- The K3s cluster is single-node and uses node-local `local-path` storage.
- Restrict SSH and administrative interfaces to trusted IPs.
- Do not expose Kubernetes API port `6443` publicly.
- Never commit `.env`, passwords, tokens, kubeconfig files or private SSH keys.
- Use Docker Hub access tokens and a least-privilege GitHub PAT.
- Keep deployed image tags pinned to Git commit SHAs for traceability.
- Review AWS costs regularly.
