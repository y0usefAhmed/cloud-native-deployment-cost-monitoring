# Kubernetes Deployment on Amazon EKS

## 1. Overview

Deployed a containerized Flask application to Amazon EKS using Kubernetes manifests.

The deployment uses two application replicas and exposes the application through an internal Kubernetes Service and an internet-facing AWS Application Load Balancer.

## 2. EKS Cluster

| Component | Configuration |
|---|---|
| Cluster Name | `main` |
| AWS Region | `us-east-1` |
| Kubernetes Version | `1.35` |
| Worker Nodes | 2 |
| Instance Type | `t3.medium` |
| Node Placement | Private Subnets |
| Node Group | Managed Node Group |

Both worker nodes reached the `Ready` state.

## 3. Container Image

- Registry: Amazon ECR
- Repository: `cloud-native-app`
- Image tag: `c2c33bf5b52e34fe9c910618ac2c3cf0f519ced2`
- Image delivery: GitHub Actions
- Authentication: GitHub Actions OIDC

## 4. Kubernetes Deployment

Created a Kubernetes Deployment with:

- 2 replicas of the Flask application.
- Container image stored in Amazon ECR.
- Container port: `5000`.
- Kubernetes manages the desired replica count.

Both application Pods reached `Running` and `Ready`.

## 5. Kubernetes Service

Created a ClusterIP Service to provide stable internal access to the application Pods.

- Service type: `ClusterIP`
- Service port: `5000`
- Target port: `5000`

## 6. AWS Load Balancer Controller

Deployed AWS Load Balancer Controller version `v3.7.1`.

Configuration:

- EKS cluster: `main`
- AWS Region: `us-east-1`
- Controller namespace: `kube-system`
- Ingress class: `alb`
- IAM permissions: Dedicated IAM role
- AWS authentication: EKS Pod Identity

The controller reached the `Running` state.

## 7. Ingress and Application Load Balancer

Created an Ingress resource using:

- Ingress class: `alb`
- Scheme: `internet-facing`
- Target type: `ip`
- Backend: Kubernetes application Service
- Listener: HTTP port `80`

AWS Load Balancer Controller automatically provisioned an Application Load Balancer and its associated Target Group.

**ALB DNS:**

`k8s-default-cloudnat-18dceb38bc-1594805755.us-east-1.elb.amazonaws.com`

## 8. Application Verification

Verified the application through the ALB DNS endpoint.

The application became accessible externally after the ALB DNS issue was resolved.

## 9. Key Outcomes

- Deployed a containerized application to Amazon EKS.
- Used Kubernetes Deployments and Services.
- Ran multiple application replicas.
- Integrated Amazon ECR with Kubernetes.
- Configured AWS Load Balancer Controller.
- Exposed the application using an internet-facing ALB.
- Used IAM and EKS Pod Identity for controller permissions.
- Integrated the deployment workflow with GitHub Actions and OIDC.

## 10. Evidence

Screenshots will be stored under:

`docs/screenshots/k8s/`

Evidence to capture:
- EKS worker nodes in Ready state.
- Application Pods running.
- Deployment and Service status.
- AWS Load Balancer Controller running.
- Ingress showing the ALB DNS.
- Application successfully responding through the ALB.
