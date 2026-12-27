# Deploy Microservices on Amazon EKS with Helm & HPA

This project demonstrates deploying a containerized WordPress microservice onto an Amazon EKS (Elastic Kubernetes Service) cluster using **Helm**, exposing it externally via an **AWS Elastic Load Balancer (ELB)**, and configuring a **Horizontal Pod Autoscaler (HPA)** load-tested with **Siege**.

## Architecture & Tools
- **Cloud Provider:** AWS (Amazon EKS, EC2, ELB)
- **Region:** `us-east-2`
- **Cluster Details:** `enterprise-cluster` (Kubernetes `v1.37`, 3 managed `t3.medium` nodes, autoscale min 3 / max 6)
- **CLI & Package Management:** `aws-cli`, `eksctl` (`v0.232.0`), `kubectl`, `helm` (`v4.3.3`)
- **Application & Load Testing:** WordPress (`latest`), Siege (`jstarcher/siege`)

---

## Step-by-Step Deployment

### 1. Create the EKS Cluster
Provisioned a managed Kubernetes cluster across three availability zones (`us-east-2a`, `us-east-2b`, `us-east-2c`):
```bash
eksctl create cluster \
  --name enterprise-cluster \
  --region us-east-2 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 3 \
  --nodes-max 6 \
  --managed