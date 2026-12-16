# Boutique Microservices on AWS EKS

A hands-on DevOps project where I deployed a 7-service e-commerce app (**Boutique**) from my local Ubuntu laptop to **AWS EKS** using **Terraform**, **GitHub Actions**, **Argo CD**, **Prometheus**, and **Grafana**.

I built this to practice how real teams connect infrastructure, CI/CD, GitOps, and monitoring together instead of learning each tool in isolation.

[docs/screenshots/01-app-live.png]

---

## What's Inside

The app is a microservices e-commerce store where each backend service has its own Dockerfile and its own database inside PostgreSQL:

| Component | What It Does |
| --- | --- |
| **Frontend** | React app served with Nginx |
| **Gateway** | Single entry point routing requests to backend services |
| **Auth Service** | User signup, login, and JWT tokens (`auth_db`) |
| **Product Service** | Product catalog (`products_db`) |
| **Orders Service** | Order handling (`orders_db`) |
| **User Service** | User profiles (`users_db`) |
| **PostgreSQL** | Stateful database backed by AWS EBS storage |

## How Everything Connects

```mermaid
flowchart LR
    Code["Git Push"] --> CI["GitHub Actions (7-Job Matrix)"]
    CI --> ECR["Amazon ECR"]
    CI --> Git["GitHub (gitops/ Manifests)"]
    Git --> Argo["Argo CD"]
    Argo --> EKS["AWS EKS Cluster"]
    ECR --> EKS
    EKS --> Mon["Prometheus & Grafana"]
```

## Tools Used

- **Containers:** Docker (multi-stage builds), Docker Compose
- **Infrastructure as Code:** Terraform (VPC, Subnets, EKS, ECR, IAM, EBS CSI Driver, Helm)
- **CI/CD & GitOps:** GitHub Actions, Kubernetes (Kustomize), Argo CD
- **Monitoring:** Prometheus, Grafana, Alertmanager, Node Exporter
- **Cloud:** AWS (`us-east-1`)

---

## Step-by-Step Build

### 1. Local Setup with Docker Compose

Before touching AWS, I built the React frontend and TypeScript backend services locally (`npm install && npm run build`) and ran everything with `docker compose up -d --build`. Testing locally first made it easy to confirm service-to-service communication and dashboards before spending cloud credits.

### 2. AWS Infrastructure with Terraform

I used modular Terraform under `devops-aiops-project/projects/Infrastructure/` to spin up the VPC, 3 subnets across Availability Zones, 7 ECR repositories, IAM roles, the AWS EBS CSI driver, and the EKS cluster (`eks-cluster`). Terraform's Helm provider also installed **Argo CD** and **kube-prometheus-stack** automatically during `terraform apply`.

```bash
cd devops-aiops-project/projects/Infrastructure
terraform init
terraform plan
terraform apply -auto-approve
aws eks update-kubeconfig --region us-east-1 --name eks-cluster
```

[docs/screenshots/05-aws-eks-ecr.png]

### 3. CI Pipeline with GitHub Actions

To avoid building 7 Docker images one by one, `.github/workflows/ci.yml` uses a **matrix strategy** to build and push all services to Amazon ECR in parallel (~2 minutes total). After pushing, an `update-manifests` job commits the new image SHA tags directly into the `gitops/` folder.

[docs/screenshots/02-github-actions-ci.png]

### 4. GitOps Delivery with Argo CD

Instead of running manual `kubectl apply` every time an image changes, I connected the repository to **Argo CD** (`gitops/argo-cd.yml`). Argo CD watches the `main` branch and automatically keeps the `boutique` namespace in sync. I also tested self-healing by manually deleting the `orders` deployment and watching Argo CD recreate it within seconds.

[docs/screenshots/03-argocd-synced.png]

### 5. Monitoring with Prometheus & Grafana

Every microservice exposes metrics at `/metrics`. Prometheus scrapes them continuously, and Grafana visualizes live pod CPU, memory usage, restart counts, and gateway HTTP request rates (`rate(http_requests_total[5m])`).

[docs/screenshots/04-grafana-dashboard.png]

---

## Real Issues I Ran Into & Fixed

- **`InvalidImageName` / `ImagePullBackOff` on EKS:** Pods initially failed to pull images because local manifests pointed to outdated tags while GitHub had the new ECR SHAs. Fixing the ECR image URIs and letting Argo CD sync directly from Git resolved the drift.
- **Empty PostgreSQL on Kubernetes (`CrashLoopBackOff`):** Unlike Docker Compose, PostgreSQL starts empty on an EKS persistent volume, so backend pods failed with `database "auth_db" does not exist`. Checking `kubectl logs -f` pointed me to the root cause, and running the Kubernetes Job (`gitops/database/restore-job.yml`) initialized all four databases and seed data cleanly.
- **Persistent Storage Binding:** Enabled the AWS EBS CSI Driver add-on in Terraform so PostgreSQL's PersistentVolumeClaim could mount an EBS volume on EKS.
- **Cost Control & Cleanup:** Deleted the `boutique` namespace first so Kubernetes released the EBS volume, then ran `terraform destroy -auto-approve` from `Infrastructure/` to remove all 32 AWS resources and stop hourly