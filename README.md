# PharmOps GitOps – Kubernetes Deployment Automation with Argo CD

**A declarative GitOps repository for managing multi-service Kubernetes deployments on Amazon EKS using Argo CD, Helm, and Kubernetes manifests.**

[![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?logo=kubernetes)](https://kubernetes.io/)
[![Helm](https://img.shields.io/badge/Helm-Package%20Management-0F1689?logo=helm)](https://helm.sh/)
[![Argo CD](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?logo=argo)](https://argo-cd.readthedocs.io/)
[![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazon-aws)](https://aws.amazon.com/)

---

## Project Overview

PharmOps GitOps is the Kubernetes continuous delivery configuration repository for the PharmOps microservices platform.

It follows the GitOps approach, where Git acts as the source of truth for the desired state of Kubernetes applications. Argo CD continuously monitors the repository and reconciles the Kubernetes cluster with the configurations stored in Git.

The repository manages five application services using a combination of reusable Helm charts and native Kubernetes manifests.

The primary objective is to implement a maintainable deployment strategy with version-controlled configurations, environment-specific values, declarative application management, and automated synchronization through Argo CD.

**Companion Repository:** [PharmOps – Application and AWS Infrastructure](https://github.com/patilpreet21/pharmops)

## Architecture

```mermaid
flowchart TB
    Dev[Developer]
    AppRepo[PharmOps Application Repository]
    CI[GitHub Actions CI/CD]
    ECR[Amazon ECR]
    GitOps[PharmOps GitOps Repository]
    Argo[Argo CD]
    EKS[Amazon EKS Cluster]

    Dev --> AppRepo
    AppRepo --> CI
    CI --> ECR
    CI -->|Image tag update| GitOps
    GitOps -->|Repository monitoring| Argo
    Argo -->|Reconciliation and Sync| EKS

    subgraph EKS["Amazon EKS"]
        UI[Pharma UI]
        API[API Gateway]
        Auth[Auth Service]
        Catalog[Drug Catalog Service]
        Notify[Notification Service]
    end
```

## Application Deployment Strategy

The repository uses two approaches for Kubernetes application deployment.

| Application | Deployment Method | Configuration |
|---|---|---|
| Pharma UI | Kubernetes YAML manifests | Deployment, Service, Ingress |
| API Gateway | Helm | Shared chart + service values |
| Auth Service | Helm | Shared chart + service values |
| Drug Catalog Service | Helm | Shared chart + service values |
| Notification Service | Helm | Shared chart + service values |

### Why use both Helm and Kubernetes manifests?

- **Helm:** Provides reusable templates and centralized deployment configuration for backend microservices.
- **Kubernetes manifests:** Demonstrates direct declarative resource management for the frontend application.

This approach avoids duplicating common backend deployment templates while retaining flexibility for individual services.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | AWS |
| Container Orchestration | Amazon EKS, Kubernetes |
| GitOps Controller | Argo CD |
| Package Management | Helm |
| Configuration Management | YAML, Kubernetes manifests |
| Container Registry | Amazon ECR |
| Database | PostgreSQL |
| Secrets Management | AWS Secrets Manager, External Secrets Operator |
| Identity and Access | AWS IAM, Kubernetes RBAC |
| Networking | Kubernetes Services, Ingress |
| Version Control | Git, GitHub |
| CI/CD Integration | GitHub Actions |

## Key Implementations

### 1. GitOps Continuous Delivery with Argo CD

Argo CD manages application deployments by continuously monitoring the GitOps repository.

- Declarative Kubernetes application configuration.
- Git repository as the desired state.
- Individual Argo CD Application resources for microservices.
- Automated synchronization of repository changes.
- Application deployment management through Argo CD.
- Argo CD AppProject configuration for application organization and access boundaries.

### 2. Reusable Helm Chart Management

A common Helm chart is maintained for four backend microservices.

The shared chart includes templates for:

- Kubernetes Deployments.
- Kubernetes Services.
- Ingress resources.
- ConfigMaps.
- ServiceAccounts.
- Horizontal Pod Autoscalers.
- Shared Helm template helpers.

Service-specific configuration is maintained through separate values files.

This makes it easier to reuse deployment templates and maintain consistent configurations across services.

### 3. Environment-Specific Configuration

The repository separates application values by environment.

```text
envs/
├── dev/
│   ├── values-api-gateway.yaml
│   ├── values-auth-service.yaml
│   ├── values-catalog-service.yaml
│   └── values-notification-service.yaml
├── qa/
└── prod/
```

This approach allows different configuration values to be maintained without duplicating the complete Helm chart.

### 4. Native Kubernetes Manifest Management

The Pharma UI is deployed using native Kubernetes YAML manifests rather than Helm.

Resources include:

- Deployment.
- Service.
- Ingress.
- ConfigMap.
- ServiceAccount.

This provides an additional example of managing Kubernetes resources declaratively.

### 5. Security and Access Management

The repository includes configurations for:

- Kubernetes namespaces and RBAC.
- ServiceAccount configuration.
- AWS IAM role association for supported workloads.
- External Secrets Operator integration.
- External secret synchronization configurations.
- Argo CD AppProject resource restrictions.

Sensitive application credentials are managed through the external secrets integration rather than being intentionally stored as plaintext application values.

### 6. Database Initialization

The `db-init/` directory contains PostgreSQL schema initialization scripts for the PharmOps application.

This keeps database initialization configuration version-controlled alongside the application deployment configuration.

### 7. Kubernetes Application Health and Scaling

The shared Helm chart supports:

- Liveness probes.
- Readiness probes.
- CPU and memory requests and limits.
- Configurable replica counts.
- Optional Horizontal Pod Autoscaler configuration.
- Service-specific environment variables and volume configuration.

These configurations help standardize application deployment and resource management.

## Repository Structure

```text
pharmops-gitops/
│
├── argocd/
│   ├── install/
│   ├── projects/
│   └── apps/
│       └── dev/
│           ├── pharma-ui/
│           ├── api-gateway/
│           ├── auth-service/
│           ├── catalog-service/
│           └── notification-service/
│
├── db-init/
│   └── 01-schemas.sql
│
├── envs/
│   ├── dev/
│   ├── qa/
│   └── prod/
│
├── helm-charts/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│
├── k8s-manifests/
│   └── pharma-ui/
│
├── k8s/
│   ├── namespaces.yaml
│   ├── rbac/
│   ├── ingress/
│   └── external-secrets/
│
└── README.md
```

## Deployment Workflow

### Step 1: Clone the GitOps Repository

```bash
git clone https://github.com/patilpreet21/pharmops-gitops.git

cd pharmops-gitops
```

### Step 2: Validate Helm Configuration

```bash
helm lint ./helm-charts
```

### Step 3: Render Kubernetes Manifests

```bash
helm template api-gateway ./helm-charts \
  -f envs/dev/values-api-gateway.yaml
```

This renders the Kubernetes resources locally for configuration review.

### Step 4: Configure Argo CD

Ensure Argo CD is installed and configured on the target EKS cluster.

Apply the Argo CD project configuration:

```bash
kubectl apply -f argocd/projects/pharma-project.yaml
```

### Step 5: Register Applications

Apply the application manifests from the `argocd/apps/dev/` directory.

Argo CD will monitor the configured Git repository and manage the application synchronization according to each Application resource's sync policy.

### Step 6: Verify Deployments

```bash
kubectl get applications -n argocd

kubectl get pods -n dev

kubectl get services -n dev

kubectl get ingress -n dev
```

**Note:** The complete infrastructure provisioning and cluster bootstrap process is documented in the companion application/infrastructure repository.

## GitOps Deployment Lifecycle

1. Developer updates application source code.
2. GitHub Actions builds and publishes a new Docker image to Amazon ECR.
3. The corresponding image tag is updated in the GitOps configuration repository.
4. Argo CD detects the Git change.
5. Argo CD reconciles the desired configuration with the EKS cluster.
6. Kubernetes performs the application deployment.

## Key Skills Demonstrated

- GitOps architecture and continuous delivery.
- Argo CD application management.
- Helm chart development and templating.
- Kubernetes Deployments, Services and Ingress.
- Multi-service deployment configuration.
- Environment-specific configuration management.
- Kubernetes RBAC and ServiceAccounts.
- AWS IAM integration.
- External secrets management.
- Kubernetes health checks and autoscaling configuration.
- Declarative infrastructure and deployment management.

## Related Repository

**PharmOps – Application and AWS Infrastructure**

[https://github.com/patilpreet21/pharmops](https://github.com/patilpreet21/pharmops)

This companion repository contains the application source code, Terraform infrastructure configuration, and CI/CD implementation for the PharmOps platform.

---

## Author

**Preet Patil**

AWS DevOps Engineer | AWS | Terraform | Docker | Kubernetes | GitOps | CI/CD

**GitHub: [patilpreet21](https://github.com/patilpreet21)  |  LinkedIn: [Preet Patil](https://www.linkedin.com/in/preet-patil/)**

---

⭐ Explore the repository to see how Helm, Kubernetes, and Argo CD can be integrated to implement GitOps-based application delivery on AWS.
