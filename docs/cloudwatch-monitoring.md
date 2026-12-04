# CloudWatch Monitoring

## Overview

Amazon CloudWatch is used to monitor the EKS cluster, collect Kubernetes metrics, and centralize container logs.

## 1. CloudWatch Observability Add-on

Installed the `amazon-cloudwatch-observability` EKS add-on on cluster `main` in `us-east-1`.

- Container Insights enabled.
- CloudWatch Agent deployed.
- Fluent Bit deployed for log collection.
- EKS Pod Identity used for AWS permissions.
- IAM policy: `CloudWatchAgentServerPolicy`.

## 2. Container Logs

The following CloudWatch Log Groups were created:

- `/aws/containerinsights/main/application`
- `/aws/containerinsights/main/dataplane`
- `/aws/containerinsights/main/host`
- `/aws/containerinsights/main/performance`

Log streams were observed in the application log group, confirming that log events were being received.

## 3. Container Insights Metrics

Verified that metrics were available under the `ContainerInsights` namespace.

Examples include:

- `node_cpu_utilization`
- `node_memory_utilization`
- `pod_cpu_utilization`
- `pod_memory_utilization`
- `pod_status_running`
- `pod_status_ready`
- `pod_number_of_container_restarts`

These metrics provide visibility into node resources, pod health, and container behavior.

## 4. CloudWatch Alarm

Created a CloudWatch alarm:

- **Name:** `EKS-Node-CPU-High-main`
- **Purpose:** Monitor high CPU utilization on EKS worker nodes.
- **Threshold:** 80%
- **Evaluation:** 5 consecutive one-minute periods.
- **Notification topic:** `eks-cloudwatch-alerts`

The alarm was created in the CloudWatch console. Its final state and email notification delivery were not independently verified.

## 5. Outcome

CloudWatch monitoring was integrated with the EKS cluster to provide centralized container logs, Kubernetes metrics, and CPU utilization alerting.

## Evidence

Screenshots are stored in `docs/screenshots/cloudwatch/`.