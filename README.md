# Multi-Cloud Kubernetes Deployment with Consul Service Mesh for E-Commerce Microservices

## Overview
This repository contains the infrastructure code, Kubernetes manifests, and Consul configuration needed to deploy a multi-cloud e-commerce application across Amazon EKS and Google GKE.

The application is based on the Google Cloud microservices demo and follows the multi-cluster Consul service mesh workflow demonstrated in TechWorld with Nana's Consul crash course. For this project, the publicly available Google demo container images are used directly inside the Kubernetes manifests, which is acceptable for the homework requirement.

The completed system demonstrates:

- AWS EKS as the primary Kubernetes environment
- Google GKE as the secondary cloud environment
- Consul service mesh with mesh gateways on both clusters
- Consul peering between cloud environments
- Cross-cluster service export/import for failover of `shippingservice`

## Acknowledgements
This project is based on publicly available learning materials and sample software from the following original authors:

- TechWorld with Nana: [Consul Crash Course (YouTube)](https://www.youtube.com/watch?v=s3I1kKKfjtQ)
- TechWorld with Nana project repository: [consul-crash-course](https://gitlab.com/twn-youtube/consul-crash-course)
- Google Cloud Platform sample application: [microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)

All credit for the original tutorial flow, sample application idea, and supporting source materials belongs to the original authors.

## Architecture Overview
The system is split across two Kubernetes clusters in two different cloud providers:

- AWS EKS: primary cluster for infrastructure provisioning and application deployment
- Google GKE: secondary cluster used for Consul peering and failover validation

Consul is installed on both clusters with sidecar injection, TLS, UI, and mesh gateways enabled. After both Consul datacenters are running, a peer connection is created between the clusters through the Consul UI. The `shippingservice` is exported from GKE and imported into EKS, then a `ServiceResolver` configures failover so the application can resolve the remote service when the primary deployment is unavailable.

## Setup and Deployment Instructions

### Prerequisites
Install the following tools before starting:

- Terraform
- AWS CLI
- Google Cloud CLI (`gcloud`)
- kubectl
- Helm
- A working AWS account
- A working Google Cloud project

### 1. Provision AWS Infrastructure with Terraform
Run the following steps from the `terraform/` directory.

```sh
cd terraform
```

Create a `terraform.tfvars` file and provide AWS credentials and your desired AWS region. This repository should be used with `ap-southeast-1` to match the deployed EKS cluster.

```tfvars
aws_access_key_id     = "your-aws-access-key-id"
aws_secret_access_key = "your-aws-secret-access-key"
aws_region            = "ap-southeast-1"
```

Initialize and apply the Terraform configuration:

```sh
terraform init -upgrade
terraform apply -var-file terraform.tfvars
```

This creates the AWS VPC, subnets, EKS cluster, node group, and EBS CSI add-on required by Consul.

### 2. Connect kubectl to AWS EKS

Use this skeleton command to connect kubectl to your AWS EKS cluster (replace the placeholders with your values):

```sh
# AWS EKS: update kubeconfig for your cluster
aws eks update-kubeconfig --region <aws-region> --name <eks-cluster-name>
# Example:
# aws eks update-kubeconfig --region ap-southeast-1 --name myapp-eks-cluster
```

Confirm the cluster connection:

```sh
kubectl get nodes
kubectl get svc
```

### 3. Deploy the E-Commerce Application on AWS
Move to the Kubernetes manifests directory and deploy the base application:

```sh
cd ../kubernetes
kubectl apply -f config.yaml
```

Check pods and services:

```sh
kubectl get pods
kubectl get services
```

As in the Nana demo, `paymentservice` may initially appear in a failed state. This is part of the tutorial flow before re-deploying the Consul-integrated version.

### 4. Create gp3 Storage for Consul on AWS
Consul storage on EKS uses the gp3 storage class from this repository:

```sh
kubectl apply -f consul-ebs-gp3.yaml
```

### 5. Install Consul on AWS EKS
Add the Helm repository and install Consul using the provided values file:

```sh
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update
helm install eks hashicorp/consul --version 1.0.0 --values consul-values.yaml --set global.datacenter=eks
```

Verify the Consul resources:

```sh
kubectl get pods
kubectl get services
```

### 6. Re-deploy the Application with Consul Sidecars on AWS
Delete the original manifests and apply the Consul-ready version:

```sh
kubectl delete -f config.yaml
kubectl apply -f config-consul.yaml
```

### 7. Create and Connect the Google GKE Cluster
Create a GKE cluster from Google Cloud Console. The deployed cluster for this project is:

- Cluster name: `gcp-cluster`
- Zone: `asia-southeast1-a`
- Project: `consul-multicloud`

Reference screenshot:

![GKE cluster created](screenshots/gcp-cluster.png)

Before connecting the cluster for Consul peering, make sure the required firewall rule is configured in Google Cloud to allow Consul traffic on ports `443`, `8443`, and `8502`.

Reference screenshot:

![GCP firewall rule for Consul peering](screenshots/firewall-setup.png)

gcloud container clusters get-credentials gcp-cluster --zone asia-southeast1-a --project consul-multicloud

Use this skeleton command to connect kubectl to your GCP GKE cluster (replace the placeholders with your values):

```sh
# GCP GKE: get credentials for your cluster
gcloud container clusters get-credentials <gke-cluster-name> --zone <gcp-zone> --project <gcp-project-id>
# Example:
# gcloud container clusters get-credentials gcp-cluster --zone asia-southeast1-a --project consul-multicloud
```

Confirm connectivity:

```sh
kubectl get nodes
```

### 8. Install Consul on GKE
With the GKE context active, install Consul:

```sh
helm install gke hashicorp/consul --version 1.0.0 --values consul-values.yaml --set global.datacenter=gke
```

Deploy the application manifests to GKE:

```sh
kubectl apply -f config-consul.yaml
```

### 9. Enable Mesh Gateways on Both Clusters
Apply the mesh configuration to both EKS and GKE:

```sh
kubectl apply -f consul-mesh-gateway.yaml
kubectl get mesh
```

The mesh is configured to route peered traffic through mesh gateways.

### 10. Establish Consul Peering
Open the Consul UI for the AWS and GKE datacenters using the `consul-ui` load balancer service on each cluster.

Peering workflow used in this project:

1. In AWS Consul (`eks`), create a peer named `gke`
2. Generate the peering token
3. In GKE Consul (`gke`), establish a peer named `eks`
4. Paste the token generated from AWS
5. Confirm both peers become `Active`

### 11. Configure Service Export and Failover
With the GKE context active, export the `shippingservice` so EKS can import it:

```sh
kubectl apply -f exported-service.yaml
```

Switch back to the EKS context and apply the failover resolver:

```sh
kubectl apply -f service-resolver.yaml
```

Important note: if you use the peer name `gke`, make sure the peer name inside `service-resolver.yaml` matches your actual Consul peer name before applying it.

### 12. Validate Failover
To test application failover, delete the local `shippingservice` deployment on the primary cluster:

```sh
kubectl delete deployment shippingservice
```

If Consul peering and service export are configured correctly, the application should continue resolving `shippingservice` from the GKE peer.

## Evidence and Screenshots

### 1. Google GKE Cluster Created
![GKE cluster created](screenshots/gcp-cluster.png)

This screenshot shows the Google Kubernetes Engine cluster `gcp-cluster` running in project `consul-multicloud`.

### 2. GCP Firewall Rule for Consul Peering
![Firewall rule for Consul ports](screenshots/firewall-setup.png)

This screenshot shows the firewall rule allowing inbound traffic on ports `443`, `8443`, and `8502`, which are required for Consul cross-cloud peering through public endpoints.

### 3. Consul Services Running on Both Clusters
![Consul services on EKS and GKE](screenshots/consul-ui.png)

This screenshot shows Consul UI service pages for both datacenters, confirming that Consul, mesh gateways, and application services are running in the service mesh.

### 4. Peer Token Generation Started in AWS Consul
![Generate peer token in AWS Consul](screenshots/make-token.png)

This screenshot shows the AWS Consul datacenter creating a new peer connection named `gke`.

### 5. Peer Token Generated in AWS Consul
![Generated peer token](screenshots/conn-token.png)

This screenshot shows the generated peering token from the AWS side, which is copied and used on the GKE side.

### 6. Token Added on the GKE Side
![Establish peering on GKE](screenshots/add-token.png)

This screenshot shows the GKE Consul UI where the `eks` peer is created and the token from AWS is pasted to complete peering.

### 7. Peering and Service Exchange Active
![Imported and exported services active](screenshots/peer-connection.png)

This screenshot shows the final successful result:

- `shippingservice` is exported from GKE
- `shippingservice` is imported into EKS
- both peer connections are active

## References
- TechWorld with Nana YouTube tutorial: [https://www.youtube.com/watch?v=s3I1kKKfjtQ](https://www.youtube.com/watch?v=s3I1kKKfjtQ)
- TechWorld with Nana repository: [https://gitlab.com/twn-youtube/consul-crash-course](https://gitlab.com/twn-youtube/consul-crash-course)
- Google microservices demo repository: [https://github.com/GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- Consul on Kubernetes Helm reference: [https://developer.hashicorp.com/consul/docs/k8s/helm](https://developer.hashicorp.com/consul/docs/k8s/helm)
