# Deploy WordPress on Amazon EKS with Helm

This repository contains a Helm chart for a WordPress workload on Amazon EKS. The chart supports persistent storage, optional Horizontal Pod Autoscaling, Kubernetes Ingress, and Gateway API HTTPRoute.

> WordPress is a content-management application, not a microservice. The chart directory retains its original name, but this README describes the workload accurately.

## Architecture and tools

- **Cloud:** Amazon EKS
- **Example cluster:** enterprise-cluster in us-east-2
- **Application:** WordPress container
- **Packaging:** Helm chart in my-microservice/
- **Storage:** PersistentVolumeClaim mounted at /var/www/html
- **Exposure:** ClusterIP by default; Ingress, Gateway API, or LoadBalancer are opt-in

The example cluster configuration is not a recommendation for every workload. EKS nodes, EBS volumes, load balancers, and data transfer can incur charges.

## Prerequisites

Install and configure:

- AWS CLI credentials authorized to create and manage EKS resources.
- eksctl, kubectl, and Helm.
- An EKS-compatible storage provisioner and a default StorageClass, or configure persistence.storageClass.
- A MySQL-compatible database reachable from the WordPress pods.
- A Kubernetes Secret containing the database password.

Check your identity and tools:

~~~bash
aws sts get-caller-identity
aws configure get region
eksctl version
kubectl version --client
helm version
kubectl get storageclass
~~~

The default PVC uses ReadWriteOnce and is intended for one WordPress replica. The chart prevents multiple replicas with a ReadWriteOnce claim. For multiple replicas, use shared ReadWriteMany storage such as EFS, configure a suitable StorageClass, and use an external shared database.

## Validate the Helm chart

~~~bash
helm lint ./my-microservice
helm template wordpress ./my-microservice --namespace wordpress
~~~

The default render should include a PersistentVolumeClaim and health probes, use a ClusterIP Service, and omit an HTTPRoute.

## Deploy

### 1. Create or select an EKS cluster

Example cluster creation:

~~~bash
eksctl create cluster \
  --name enterprise-cluster \
  --region us-east-2 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 3 \
  --nodes-max 6 \
  --managed
~~~

Confirm your context and nodes:

~~~bash
aws eks update-kubeconfig --name enterprise-cluster --region us-east-2
kubectl config current-context
kubectl get nodes -o wide
kubectl get storageclass
~~~

Ensure the EBS CSI driver or your chosen storage provisioner is installed and the selected StorageClass can provision the requested volume.

### 2. Create the WordPress database Secret

The chart does not create a database. Use an existing MySQL-compatible database (Amazon RDS is a better production choice than a database inside the WordPress pod). Create a Kubernetes Secret for the password:

~~~bash
kubectl create namespace wordpress
kubectl create secret generic wordpress-db \
  --namespace wordpress \
  --from-literal=password='REPLACE_WITH_DATABASE_PASSWORD'
~~~

Do not commit the password or put it directly in Helm values. Provide the database endpoint, name, user, and Secret name when installing the chart.

### 3. Install the chart

The default Service is ClusterIP, persistence is enabled, and Gateway API is disabled. Configure the existing database and Secret:

~~~bash
helm upgrade --install wordpress ./my-microservice \
  --namespace wordpress \
  --set wordpress.database.host='YOUR_DATABASE_ENDPOINT:3306' \
  --set wordpress.database.name='wordpress' \
  --set wordpress.database.user='wordpress_app' \
  --set wordpress.database.existingSecret='wordpress-db' \
  --set wordpress.database.passwordKey='password'
~~~

If you are doing a temporary lab and want a cloud load balancer instead of configuring an Ingress or Gateway, explicitly set:

~~~bash
--set service.type=LoadBalancer
~~~

Check the release, pods, service, and PVC:

~~~bash
helm status wordpress --namespace wordpress
kubectl get deployments,pods,services,pvc --namespace wordpress
kubectl get events --namespace wordpress --sort-by=.lastTimestamp
~~~

Wait for the PVC to bind and the pod to become Ready. The startup, readiness, and liveness probes check /wp-login.php; the readiness probe will not pass until WordPress can serve that endpoint.

### 4. Optional: enable Gateway API

Gateway API is disabled by default because this repository does not create a Gateway or install a Gateway controller. After installing a compatible controller and creating a Gateway, enable the route and set its parent reference and hostname to match your cluster:

~~~bash
helm upgrade --install wordpress ./my-microservice \
  --namespace wordpress \
  --set httpRoute.enabled=true \
  --set httpRoute.parentRefs[0].name='YOUR_GATEWAY_NAME' \
  --set httpRoute.parentRefs[0].sectionName='http' \
  --set httpRoute.hostnames[0]='wordpress.example.com'
~~~

Use TLS and DNS configuration appropriate to your Gateway controller before exposing the application publicly.

### 5. Optional: enable autoscaling

Autoscaling is disabled by default. The default ReadWriteOnce claim supports one replica only. To scale beyond one replica, first configure shared ReadWriteMany storage and an external database, then set persistence.accessModes to ReadWriteMany, choose the corresponding StorageClass, and raise autoscaling.maxReplicas.

The HPA uses CPU utilization and requires resource requests and Metrics Server. A load test alone does not prove scaling; inspect the HPA and Deployment replica count while the test runs.

## Health checks and persistence

- **Startup probe:** allows WordPress time to initialize before other probes begin.
- **Readiness probe:** removes the pod from Service endpoints if /wp-login.php is unavailable.
- **Liveness probe:** restarts a container that repeatedly fails the application endpoint check.
- **PVC:** stores WordPress files under /var/www/html; the claim is created by the chart unless persistence.existingClaim is set.
- **Storage class:** an empty persistence.storageClass uses the cluster default StorageClass.

For a single replica on EBS, ReadWriteOnce is appropriate. Multi-replica WordPress needs shared content storage and a shared database; do not simply increase HPA replicas while keeping the default EBS claim.

## Cleanup

Remove the Helm release and namespace:

~~~bash
helm uninstall wordpress --namespace wordpress
kubectl delete namespace wordpress
~~~

Delete the EKS cluster when finished:

~~~bash
eksctl delete cluster --name enterprise-cluster --region us-east-2
~~~

Also remove any separately created database, storage volumes, Secrets, or load balancers that are not removed with the Helm release.

## Repository layout

~~~text
.
├── README.md
└── my-microservice/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── deployment.yaml
        ├── pvc.yaml
        ├── hpa.yaml
        ├── ingress.yaml
        ├── service.yaml
        └── httproute.yaml
~~~
