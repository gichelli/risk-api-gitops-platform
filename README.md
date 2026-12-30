# Risk API - End-to-End MLOps, Terraform & GitOps Delivery Platform

> **Architecture Showcase:** This repository documents the system architecture, Infrastructure-as-Code provisioning, CI/CD security gates, and Kubernetes GitOps delivery lifecycle across three private production repositories (`platform_infrastructure`, `risk_api`, and `risk_api_gitops`). Source code and deployment manifests remain private and are available for live walkthroughs during technical interviews.

---

## Three-Repo System Architecture

```mermaid
flowchart TD
    subgraph Infra["1. Cloud Infrastructure (platform_infrastructure - Terraform HCL)"]
        TF["Terraform IaC"] --> EKS["AWS EKS Cluster"]
        TF --> ECR["Amazon ECR Registry"]
        TF --> IAM["IAM / OIDC and Secrets Manager"]
    end

    subgraph App["2. Application and CI/CD (risk_api - Python / Flask)"]
        Dev["Developer Pull Request"] --> CI["GitHub Actions CI (Pytest, Flake8, Smoke)"]
        Dev --> Sec["Trivy Container Security Scan"]
        CI --> Merge["Merge to main"]
        Sec --> Merge
        Merge --> Build["Build Non-Root Docker Image"]
        Build --> ECR
        Build --> Dispatch["GitHub Repository Dispatch Event"]
    end

    subgraph Delivery["3. GitOps Delivery (risk_api_gitops - Helm / ArgoCD)"]
        Dispatch --> GitOpsRepo["GitOps Manifests and Helm Values"]
        GitOpsRepo --> Argo["ArgoCD Controller"]
        Argo --> EKS
    end
```

---

## Environment Promotion and GitOps Flow

Deployment state is strictly decoupled from application code using declarative GitOps principles:

`Development` -> `QA` -> `Staging` -> `Production`

* **Infrastructure as Code (`platform_infrastructure`):** Provisions Amazon EKS, ECR repositories, least-privilege IAM roles, and AWS Secrets Manager integrations via modular Terraform (HCL).
* **Automated Security and Quality Gates (`risk_api`):** Every pull request enforces unit, functional, integration, security, regression, smoke, and Locust load tests alongside Trivy container vulnerability scanning before merge.
* **Declarative Kubernetes Reconciliation (`risk_api_gitops`):** Merges to `main` publish versioned non-root Docker images to Amazon ECR and trigger a GitOps manifest update reconciled automatically by ArgoCD across environments.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Infrastructure as Code** | Terraform (HCL), AWS EKS, Amazon ECR, IAM / OIDC, AWS Secrets Manager |
| **Application and Runtime** | Python 3.11, Flask, Docker (Non-root execution) |
| **CI/CD and Container Security** | GitHub Actions, Repository Dispatch, Trivy, Flake8 |
| **GitOps and Kubernetes** | ArgoCD, Helm, External Secrets Operator |
| **Testing and Load Validation** | Pytest (Unit, Functional, Integration, Security, Regression, Smoke), Locust |

---

## API Contract

### Health Check (`GET /health`)
```json
{
  "status": "healthy"
}
```

### Risk Prediction (`POST /predict`)
**Request:**
```json
{
  "features": {
    "income": 80000,
    "credit_score": 720
  }
}
```

**Response:**
```json
{
  "risk": "low"
}
```
