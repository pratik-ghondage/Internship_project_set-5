# GitOps-Based Kubernetes Application Deployment using ArgoCD

## Project Title

**GitOps-Based Kubernetes Application Deployment using ArgoCD**

---

# Introduction

Modern organizations are adopting Kubernetes for container orchestration and application deployment. Managing deployments manually using `kubectl apply` can lead to configuration drift, inconsistency, and lack of auditability.

GitOps is an operational framework that uses Git repositories as the single source of truth for declarative infrastructure and application configurations. Any change to the application or infrastructure is made through Git commits, and deployment tools automatically synchronize the desired state with the Kubernetes cluster.

In this project, a complete GitOps workflow was implemented using **Docker**, **Kubernetes (Minikube)**, **GitHub**, and **ArgoCD**. ArgoCD continuously monitors the Git repository and automatically deploys changes to the Kubernetes cluster.

---

# Project Objectives

The primary objectives of this project are:

* Containerize an application using Docker.
* Store Kubernetes manifests in a GitHub repository.
* Deploy applications on Kubernetes using Minikube.
* Install and configure ArgoCD.
* Enable automatic synchronization between GitHub and Kubernetes.
* Implement GitOps principles where deployments occur through Git commits only.
* Eliminate manual production deployments using kubectl commands.

---

# Technologies Used

| Technology            | Purpose                      |
| --------------------- | ---------------------------- |
| AWS EC2               | Hosting Environment          |
| Ubuntu Server         | Operating System             |
| Docker                | Containerization             |
| Docker Hub            | Container Registry           |
| Kubernetes (Minikube) | Container Orchestration      |
| kubectl               | Kubernetes Management        |
| Git & GitHub          | Version Control              |
| ArgoCD                | GitOps Continuous Deployment |

---

# Architecture Overview

The solution follows a GitOps workflow where GitHub acts as the source of truth.

### Workflow

1. Developer commits code changes to GitHub.
2. Docker image is built and pushed to Docker Hub.
3. Kubernetes manifests are stored in GitHub.
4. ArgoCD continuously monitors the Git repository.
5. ArgoCD detects changes and synchronizes them to Kubernetes.
6. Kubernetes pulls the updated image from Docker Hub.
7. Application is automatically deployed without manual intervention.

---

# Architecture Diagram

![Architecture Diagram](./Images/architecture-diagram.png)

The architecture consists of the following components:

### Developer

The developer updates application code and Kubernetes manifests and pushes them to GitHub.

### GitHub Repository

Stores:

* Application source code
* Dockerfile
* Kubernetes Deployment YAML
* Kubernetes Service YAML

GitHub acts as the single source of truth.

### Docker Hub

Stores versioned Docker images.

Example:

```text
pratikghondage/gitops-demo:v1
```

### ArgoCD

ArgoCD continuously monitors the GitHub repository and compares the desired state with the actual cluster state.

Features used:

* Auto Sync
* Self Heal
* Prune Resources
* Auto Create Namespace

### Kubernetes Cluster (Minikube)

Runs application workloads inside pods.

Resources deployed:

* Deployment
* Service

### End Users

Users access the application through a Kubernetes Service exposed externally.

---

# Prerequisites

Before implementation, the following environment was prepared:

### AWS Infrastructure

* EC2 Instance
* Ubuntu Server 24.04
* Instance Type: t3.medium
* Root Volume: 20 GB

### Network Configuration

Inbound Rules:

| Port        | Purpose             |
| ----------- | ------------------- |
| 22          | SSH                 |
| 80          | HTTP                |
| 443         | HTTPS               |
| 8080        | ArgoCD Access       |
| 30000-32767 | Kubernetes NodePort |

---

# Implementation Details

## Step 1: Launch AWS EC2 Instance

Created an Ubuntu EC2 instance with:

* t3.medium
* 20 GB Storage

Connected using SSH.

```bash
ssh -i key.pem ubuntu@PUBLIC_IP
```
![Architecture Diagram](./Images/instance.png)
---

## Step 2: Install Git

```bash
sudo apt update
sudo apt install git -y
```

Verify:

```bash
git --version
```

---

## Step 3: Install Docker

```bash
sudo apt install docker.io -y
```

Enable Docker:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verify:

```bash
docker --version
```

Add user to Docker group:

```bash
sudo usermod -aG docker ubuntu
```
![Architecture Diagram](./Images/docker-installation.png)
---

## Step 4: Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

chmod +x kubectl

sudo mv kubectl /usr/local/bin/
```

Verify:

```bash
kubectl version --client
```
![Architecture Diagram](./Images/kubectl.png)
---

## Step 5: Install Minikube

Download Minikube:

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```

Install:

```bash
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

Verify:

```bash
minikube version
```
![Architecture Diagram](./Images/minikude-installation.png)
---

## Step 6: Start Kubernetes Cluster

```bash
minikube start \
--driver=docker \
--cpus=2 \
--memory=3072 \
--disk-size=20g
```

Verify:

```bash
kubectl get nodes
```

Expected:

```text
minikube Ready
```
![Architecture Diagram](./Images/Screenshot%202026-06-04%20195416.png)
---

## Step 7: Create Application

Created:

```text
app/
├── Dockerfile
└── index.html
```

### index.html

```html
<!DOCTYPE html>
<html>
<head>
<title>GitOps Demo</title>
</head>
<body>
<h1>GitOps Deployment Using ArgoCD</h1>
<p>Version 1</p>
</body>
</html>
```

---

## Step 8: Create Dockerfile

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html
```

---

## Step 9: Build Docker Image

```bash
docker build -t gitops-demo:v1 .
```

---

## Step 10: Push Image to Docker Hub

Login:

```bash
docker login
```

Tag image:

```bash
docker tag gitops-demo:v1 pratikghondage/gitops-demo:v1
```

Push:

```bash
docker push pratikghondage/gitops-demo:v1
```
![Architecture Diagram](./Images/dockerhub.png)
---

## Step 11: Create Kubernetes Deployment

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: gitops-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: gitops-app

  template:
    metadata:
      labels:
        app: gitops-app

    spec:
      containers:
      - name: gitops-app
        image: pratikghondage/gitops-demo:v1
        ports:
        - containerPort: 80
```

---

## Step 12: Create Kubernetes Service

### service.yaml

```yaml
apiVersion: v1
kind: Service

metadata:
  name: gitops-service

spec:
  selector:
    app: gitops-app

  ports:
  - port: 80
    targetPort: 80

  type: NodePort
```

---

## Step 13: Push Kubernetes Manifests to GitHub

Repository Structure:

```text
gitops-argocd-project
│
├── app
│   ├── Dockerfile
│   └── index.html
│
└── k8s
    ├── deployment.yaml
    └── service.yaml
```

Initialize repository:

```bash
git init
git add .
git commit -m "Initial Commit"
git push origin main
```
![Architecture Diagram](./Images/github.png)
---

## Step 14: Install ArgoCD

Create Namespace:

```bash
kubectl create namespace argocd
```

Install ArgoCD:

```bash
kubectl apply -n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verify:

```bash
kubectl get pods -n argocd
```

All pods should be Running.

---

## Step 15: Access ArgoCD

Expose service:

```bash
kubectl patch svc argocd-server \
-n argocd \
-p '{"spec":{"type":"NodePort"}}'
```

Get initial password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d
```
![Architecture Diagram](./Images/argocd.png)

Login:

```text
Username: admin
Password: <generated-password>
```
![Architecture Diagram](./Images/argocd-Launchpage.png)
---

## Step 16: Configure GitOps Application

In ArgoCD:

### Source

Repository:

```text
https://github.com/pratik-ghondage/gitops-argocd-project.git
```

Path:

```text
k8s
```

Revision:

```text
HEAD
```


### Destination

```text
https://kubernetes.default.svc
```

Namespace:

```text
default
```

### Sync Policy

Enabled:

* Auto Sync
* Self Heal
* Prune Resources
* Auto Create Namespace

---

# Results

ArgoCD successfully synchronized the Kubernetes manifests from GitHub.

Application status:

```text
Healthy
Synced
```

Resources deployed:

* Deployment
* Service
* Pods

Git repository became the single source of truth.

![Architecture Diagram](./Images/Screenshot%202026-06-04%20212559.png)

---

# GitOps Workflow Achieved

```text
Developer
     ↓
Git Commit
     ↓
GitHub Repository
     ↓
ArgoCD Detects Change
     ↓
Automatic Synchronization
     ↓
Kubernetes Deployment Updated
     ↓
Application Running
```

No manual deployment commands are required after GitOps configuration.

---

# Challenges Faced

### Storage Issue

Initially ArgoCD pods failed due to insufficient disk space.

Error:

```text
no space left on device
```

Solution:

* Increased EC2 storage to 20 GB.
* Recreated Minikube cluster.

### ArgoCD External Access

NodePort access required additional Security Group configuration.

Solution:

* Added inbound rules.
* Used port forwarding during testing.

---

# Learning Outcomes

Through this project, I learned:

* Docker containerization concepts.
* Building and pushing Docker images.
* Kubernetes Deployments and Services.
* Minikube cluster management.
* ArgoCD installation and configuration.
* GitOps principles and workflows.
* Continuous deployment using Git repositories.
* Infrastructure automation using declarative configurations.
* Kubernetes application lifecycle management.
* Troubleshooting container and cluster issues.

---

# Conclusion

This project successfully implemented a GitOps-based deployment pipeline using Docker, Kubernetes, GitHub, and ArgoCD. GitHub was established as the single source of truth, while ArgoCD continuously monitored and synchronized application deployments to Kubernetes.

The implementation demonstrated how GitOps improves deployment consistency, traceability, automation, and operational reliability. The project eliminated manual deployment activities and provided a scalable foundation for modern cloud-native application delivery.
