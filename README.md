# Cloud-Native Deployment Platform on AWS EKS

A hands-on cloud-native project demonstrating how to containerize a Python application, deploy it to Amazon EKS, and build an automated Docker image delivery workflow using GitHub Actions and AWS.

The project also demonstrates cost-aware infrastructure decisions when designing and operating workloads on AWS.

## Project Overview

This project deploys a Flask application as a containerized workload on Amazon EKS.

The application is packaged with Docker, stored in Amazon ECR, and deployed to Kubernetes using Deployments, Services, and Ingress.

GitHub Actions automates the Docker image build and push process using AWS IAM OIDC authentication. Amazon CloudWatch provides centralized container logs and Kubernetes metrics.

## Architecture

```mermaid
flowchart TB
    Dev[Developer]
    GH[GitHub Repository]
    Actions[GitHub Actions]
    OIDC[AWS IAM OIDC Role]
    ECR[Amazon ECR]
    Internet[Internet]
    ALB[AWS Application Load Balancer]
    Ingress[Kubernetes Ingress]
    SVC[ClusterIP Service]
    Pods[Flask Application Pods x2]
    EKS[Amazon EKS]
    CW[Amazon CloudWatch]

    Dev --> GH
    GH --> Actions
    Actions --> OIDC
    OIDC --> ECR
    ECR --> EKS
    Internet --> ALB
    ALB --> Ingress
    Ingress --> SVC
    SVC --> Pods
    EKS --> CW
```

## Technology Stack

| Area | Technologies |
|---|---|
| Application | Python, Flask, Gunicorn |
| Containerization | Docker |
| Container Registry | Amazon ECR |
| Orchestration | Kubernetes, Amazon EKS |
| Networking | Amazon VPC, Subnets, Internet Gateway, NAT Gateway |
| Traffic Management | AWS Load Balancer Controller, Ingress, ALB |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions |
| Authentication | AWS IAM, GitHub OIDC, EKS Pod Identity |
| Monitoring | Amazon CloudWatch, Container Insights |

## Application

A lightweight Flask application exposing two HTTP endpoints:

- `/` — Returns the application status and welcome message.
- `/health` — Returns a health-check response.

The application listens on port `5000` and runs using Gunicorn.

## Docker

The application is containerized using a custom Dockerfile based on `python:3.13-slim`.

Implemented tasks:

- Created a Dockerfile for the Flask application.
- Installed Python dependencies.
- Built and tested the Docker image locally.
- Ran the container and verified application responses.
- Published the image to Amazon ECR.
- Enabled image scanning on push and immutable image tags in ECR.

## Kubernetes on Amazon EKS

The application runs on an Amazon EKS cluster using a managed node group.

### Cluster Configuration

| Component | Configuration |
|---|---|
| Cluster | `main` |
| AWS Region | `us-east-1` |
| Kubernetes Version | `1.35` |
| Node Group | `main-node-group` |
| Instance Type | `t3.medium` |
| Desired Nodes | 2 |
| Node Placement | Private Subnets |

### Kubernetes Resources

- **Deployment:** Maintains two application replicas.
- **Pods:** Run the Flask application containers.
- **Service:** ClusterIP service providing internal application access.
- **Ingress:** Routes incoming HTTP traffic to the application service.
- **AWS Load Balancer Controller:** Provisions and manages the Application Load Balancer.
- **EKS Pod Identity:** Provides AWS permissions to supported Kubernetes workloads.

### Application Traffic Flow

1. A user sends an HTTP request to the Application Load Balancer.
2. The ALB forwards traffic to the Kubernetes Ingress.
3. The Ingress routes the request to the ClusterIP Service.
4. The Service forwards traffic to one of the application Pods.

The application was verified through the ALB endpoint and its `/health` route.

## CI/CD with GitHub Actions

GitHub Actions automates the Docker image delivery process to Amazon ECR.

### Workflow

1. A change is pushed to the `main` branch affecting `app/**` or `docker/Dockerfile`, or the workflow is triggered manually.
2. GitHub Actions checks out the repository.
3. GitHub authenticates to AWS through OIDC.
4. Docker builds the application image.
5. The image is tagged using the Git commit SHA.
6. The image is pushed to Amazon ECR.

**Security approach:** AWS credentials are obtained through an IAM role and GitHub OIDC federation instead of storing long-lived AWS access keys in GitHub.

**Deployment note:** The workflow currently automates image build and push to ECR. Kubernetes deployment to EKS is performed separately using `kubectl` and Kubernetes manifests.

## AWS CloudWatch Monitoring

Amazon CloudWatch and Container Insights are used to monitor the EKS environment.

Implemented:

- Installed the `amazon-cloudwatch-observability` EKS add-on.
- Used EKS Pod Identity for CloudWatch agent permissions.
- Collected application, dataplane, host, and performance logs.
- Verified Kubernetes and container metrics under the `ContainerInsights` namespace.
- Created a CloudWatch alarm for high EKS worker-node CPU utilization.

The monitoring setup provides visibility into node resource utilization, pod health, container behavior, and application logs.

Further details: [CloudWatch Monitoring](docs/cloudwatch-monitoring.md).

## Cost Awareness and Infrastructure Trade-offs

Cost awareness was considered during infrastructure design.

### NAT Gateway Design

The project uses one NAT Gateway shared by the private subnets across two Availability Zones.

This reduces the fixed cost of running multiple NAT Gateways, but introduces trade-offs:

- Cross-AZ data transfer may add network charges.
- The private subnet in the second Availability Zone depends on the NAT Gateway in the first Availability Zone for outbound internet access.
- The design provides less availability than deploying one NAT Gateway per Availability Zone.

### Other Cost Considerations

The main AWS resources with ongoing costs include:

- Amazon EKS cluster control plane.
- EC2 worker nodes.
- NAT Gateway and data processing.
- Application Load Balancer.
- EBS volumes.
- CloudWatch log ingestion and storage.

The project demonstrates awareness of resource sizing, network architecture trade-offs, and cleanup of resources after testing.

AWS Budgets and automated cost monitoring are not part of the implemented scope.

## Infrastructure as Code

Terraform provisions the core AWS infrastructure, including:

- VPC and networking resources.
- Public and private subnets across two Availability Zones.
- Internet Gateway and NAT Gateway.
- Route tables and subnet associations.
- EKS cluster and managed node group.
- Required IAM roles and policies.
- Amazon ECR repository.

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yaml
├── app/
│   ├── app.py
│   └── requirements.txt
├── docker/
│   └── Dockerfile
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── ingressclass.yaml
│   └── aws-load-balancer-controller.yaml
├── terraform/
│   ├── ecr.tf
│   ├── eks.tf
│   ├── iam.tf
│   ├── networking.tf
│   ├── outputs.tf
│   ├── providers.tf
│   └── variables.tf
├── docs/
│   ├── cloudwatch-monitoring.md
│   ├── kubernetes-deployment.md
│   └── screenshots/
│       ├── cicd/
│       ├── cloudwatch/
│       ├── docker/
│       ├── infrastructure/
│       └── k8s/
└── README.md
```

## Evidence

Screenshots documenting the implementation are available under [`docs/screenshots/`](docs/screenshots/).

| Area | Evidence |
|---|---|
| Infrastructure | [Terraform apply](docs/screenshots/infrastructure/terraform-apply-success.png) |
| Docker | [Image build](docs/screenshots/docker/docker-image-build.png) · [Container running](docs/screenshots/docker/docker-container-running.png) |
| CI/CD | [GitHub Actions ECR push](docs/screenshots/cicd/github-actions-ecr-push-success.png) |
| Kubernetes | [EKS nodes](docs/screenshots/k8s/eks-nodes-ready.png) · [Workloads](docs/screenshots/k8s/kubernetes-workloads.png.png) |
| Ingress | [ALB Ingress](docs/screenshots/k8s/alb-ingress-status.png) · [Application health check](docs/screenshots/k8s/application-alb-health-check.png) |
| CloudWatch | [CPU alarm](docs/screenshots/cloudwatch/eks-node-cpu-alarm.png) |

## Project Outcomes

Through this project, I gained hands-on experience with:

- Building and running Docker containers.
- Deploying containerized applications to Kubernetes on Amazon EKS.
- Managing Kubernetes Deployments, Services, and Ingress resources.
- Integrating Amazon ECR with Kubernetes.
- Automating Docker image delivery using GitHub Actions.
- Configuring GitHub OIDC authentication with AWS IAM.
- Provisioning AWS infrastructure using Terraform.
- Monitoring Kubernetes workloads using Amazon CloudWatch.
- Evaluating infrastructure cost and availability trade-offs.

---

**Project Repository:** [GitHub - Cloud-Native Deployment Platform](https://github.com/y0usefAhmed/cloud-native-deployment-cost-monitoring)