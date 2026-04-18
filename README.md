# Multi-Cloud E-Commerce Mesh (AWS & GCP)

This repository contains the code, manifests, and scripts to deploy a multi-cloud, multi-cluster e-commerce application using HashiCorp Consul as a service mesh for failover routing.

## 🤝 Acknowledgements
* **Google Cloud Platform (GCP)**: The e-commerce microservices architecture and publicly available container images are sourced from the [GCP Microservices Demo](https://github.com/GoogleCloudPlatform/microservices-demo).
* **TechWorld with Nana**: The Consul service mesh configuration, multi-cloud federation, and failover methodologies are adapted from the [Consul Crash Course](https://gitlab.com/twn-youtube/consul-crash-course).

## 🏗️ Architecture Overview
* **Infrastructure**: One Kubernetes cluster hosted on AWS (EKS) and one hosted on Google Cloud (GKE).
* **Application**: A microservices-based e-commerce platform communicating via gRPC/REST.
* **Service Mesh (Consul)**: Provides service discovery, mTLS zero-trust security via Intentions, and cross-cloud failover. If a service goes down in the AWS cluster, Consul Mesh Gateways automatically route traffic to the healthy service in the GCP cluster.

## 📂 Repository Contents
* `/terraform/`: Scripts to provision the AWS EKS cluster.
* `/consul-manifests/`: Helm values and L7 intention YAMLs for Consul federation.
* `/kubernetes-manifests/`: Standard Kubernetes deployments for the e-commerce app, annotated for Envoy sidecar injection.

## 🚀 Deployment Steps
1. Provision EKS via Terraform and GKE via gcloud CLI.
2. Install Consul via Helm on both clusters using the respective `values.yaml` files, ensuring federation is enabled.
3. Apply the e-commerce manifests to both clusters (`kubectl apply -f kubernetes-manifests/`).
4. Apply Consul intentions to secure cross-cluster communication.