# Deploy WordPress on Amazon EKS with Helm

This repository contains a Helm chart for deploying a single WordPress workload to Amazon EKS. It includes optional templates for an HPA, Kubernetes Ingress, and Gateway API HTTPRoute. The defaults need a few adjustments before those optional features are usable; see [Chart limitations](#chart-limitations).

**Maintainer:** `dtrotter03`

## Architecture and tools

- **Cloud:** Amazon EKS in `us-east-2`
- **Example cluster:** `enterprise-cluster`, three managed `t3.medium` nodes, node group autoscaling from 3 to 6 nodes
- **Application:** WordPress container (`wordpress:latest` by default)
- **Packaging:** Helm chart in [`my-microservice/`](my-microservice/)
- **Load testing:** Siege container (`jstarcher/siege`)

The cluster settings above describe the example environment. Choose a Kubernetes version supported by EKS and your installed `eksctl`; do not assume a version based on this README is available in every region or at every time.

## Prerequisites

Install and configure:

- AWS CLI with credentials authorized to create and manage EKS, EC2, IAM, and related networking resources
- `eksctl`, `kubectl`, and Helm
- Access to an AWS region where your selected EKS Kubernetes version and instance type are available

Check your AWS identity and tools before creating resources:

```bash
aws sts get-caller-identity
aws configure get region
eksctl version
kubectl version --client
helm version
```

The sample commands below use `us-east-2` and the cluster name `enterprise-cluster`. AWS resources can incur charges.

## Deploy

### 1. Create the EKS cluster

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
```

`eksctl` normally updates the current kubeconfig context as part of cluster creation. Confirm the context and nodes:

```bash
aws eks update-kubeconfig --name enterprise-cluster --region us-east-2
kubectl config current-context
kubectl get nodes -o wide
```

### 2. Install the chart

The chart defaults enable an HTTPRoute whose parent Gateway is named `my-gateway`. Unless that Gateway and its controller already exist, disable the route and expose the Service as a Kubernetes `LoadBalancer` for this walkthrough:

```bash
helm upgrade --install wordpress ./my-microservice \
  --namespace wordpress \
  --create-namespace \
  --set httpRoute.enabled=false \
  --set service.type=LoadBalancer
```

Check the Helm release and Kubernetes resources:

```bash
helm status wordpress --namespace wordpress
kubectl get deployments,pods,services --namespace wordpress
kubectl get events --namespace wordpress --sort-by=.lastTimestamp
```

### 3. Open the application

Wait for AWS to provision the load balancer, then get its address:

```bash
kubectl get service wordpress-my-microservice --namespace wordpress --watch
```

Use the `EXTERNAL-IP`/hostname shown for the service in a browser with `http://`. The exact service name can vary if you set Helm's `nameOverride` or `fullnameOverride`; `kubectl get services -n wordpress` shows the installed name. Provisioning may take several minutes.

### 4. Run a Siege load test

Replace `<load-balancer-hostname>` with the hostname from the previous step, then start Siege from a temporary pod:

```bash
LB_URL="http://<load-balancer-hostname>"
kubectl run siege --namespace wordpress --rm -it --restart=Never \
  --image=jstarcher/siege -- siege -c 25 -t 2M "$LB_URL"
```

The command runs 25 concurrent users for two minutes and prints request and response statistics. This chart currently has autoscaling disabled by default, and the HPA template needs the fixes described below before the load test can demonstrate pod scaling.

## Chart configuration

The main settings are in [`my-microservice/values.yaml`](my-microservice/values.yaml). For example, create a local values file and pass it with `-f`:

```bash
helm upgrade --install wordpress ./my-microservice \
  --namespace wordpress --create-namespace \
  --set httpRoute.enabled=false \
  --set service.type=LoadBalancer \
  -f my-values.yaml
```

The default image tag is `latest`; pin a specific WordPress image tag for repeatable deployments. The chart's `appVersion` is `1.16.0`, but `values.yaml` explicitly sets the image tag to `latest`, so the deployed image follows `latest` unless overridden.

## Chart limitations and follow-up fixes

- **HPA:** The chart HPA template uses `apps/v2` and targets a Deployment named `wordpress`. Kubernetes Deployments use `apps/v1`, and the chart's generated Deployment name is based on the Helm release and chart name. The separate root [`hpa.yaml`](hpa.yaml) also targets a Deployment called `wordpress`, with a 50% CPU target, while chart values specify 80%. Fix the target API version and name (prefer the chart fullname helper), then use one HPA configuration source before enabling autoscaling. CPU metrics also require Metrics Server to be available in the cluster.
- **Gateway API:** `httpRoute.enabled` defaults to `true` and references a Gateway called `my-gateway`; this repository does not define that Gateway or install a Gateway controller. The deployment command disables the route. To use Gateway API, install/configure a compatible controller and Gateway, then set the parent reference and hostname to match your environment.
- **Persistence:** `persistence.enabled` and its size are declared in `values.yaml`, but the chart has no PersistentVolumeClaim template and the Deployment does not mount a claim. WordPress files are therefore not persisted by this setting. Add a PVC and mount it at the appropriate WordPress data path before relying on persistence.
- **Ingress:** Ingress is disabled by default. Enabling it requires an ingress controller and suitable host/DNS configuration.
- **Production readiness:** Review image pinning, secrets and database configuration, security contexts, probes, resource requests/limits, and TLS before using this sample for production.

## Cleanup

Remove the Helm release and namespace:

```bash
helm uninstall wordpress --namespace wordpress
kubectl delete namespace wordpress
```

Delete the EKS cluster and its managed node group when finished:

```bash
eksctl delete cluster --name enterprise-cluster --region us-east-2
```

## Repository layout

```text
.
├── README.md
├── hpa.yaml
└── my-microservice/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
```
