You can install a Kind (Kubernetes IN Docker) cluster directly on your Ubuntu server running in Oracle Cloud (OCI).

I'll guide you through setting up a Kubernetes cluster with:

- 1 Control Plane node
- 2 Worker nodes
- Docker as the container runtime
- kubectl for Kubernetes management

Since you're using an OCI Ubuntu instance, execute all the following commands after connecting through SSH.

## Step 1: Update Ubuntu

bash

```bash
sudo apt update
sudo apt upgrade -y
```

Install required utilities:

bash

```bash
sudo apt install -y curl wget apt-transport-https ca-certificates gnupg
```

## Step 2: Install Docker

Install Docker using Ubuntu's package repository:

bash

```bash
sudo apt install -y docker.io
```

Enable and start Docker:

bash

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Add your Ubuntu user to the Docker group:

bash

```bash
sudo usermod -aG docker $USER
```

Apply the group membership:

bash

```bash
newgrp docker
```

Verify Docker:

bash

```bash
docker version
```

Test Docker:

bash

```bash
docker run hello-world
```

Expected You should see `Hello from Docker!`.

## Step 3: Install kubectl

Run these commands to install the latest stable kubectl binary:

bash

```bash
KUBECTL_VERSION=$(curl -L -s https://dl.k8s.io/release/stable.txt)

curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify:

bash

```bash
kubectl version --client
```

## Step 4: Install Kind

First check your Ubuntu CPU architecture:

bash

```bash
uname -m
```

For an x86\_64 machine:

bash

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
```

For an ARM64 machine:

bash

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-arm64
```

Install Kind:

bash

```bash
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

Verify:

bash

```bash
kind version
```

Official installation guide: [Kind Quick Start](<https://kind.sigs.k8s.io/docs/user/quick-start?utm_source=chatgpt.com>).

## Step 5: Create your Kubernetes cluster

First, create a configuration file:

bash

```bash
nano kind-config.yaml
```

Paste this configuration for a three-node cluster:

yaml

```yaml

kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

Save using `Ctrl + O`, Enter, and `Ctrl + X`.

Create the cluster:

bash

```bash
kind create cluster --name devops-cluster --config kind-config.yaml --wait 5m
```

Kind will download its Kubernetes node image and start the containers.

## Step 6: Verify your Kubernetes cluster

Check cluster:

bash

```bash
kind get clusters
```

Check Kubernetes nodes:

bash

```bash
kubectl get nodes -o wide
```

Check all system pods:

bash

```bash
kubectl get pods -A
```

Expected node structure:

text

```text
NAME                          STATUS   ROLES
devops-cluster-control-plane  Ready    control-plane
devops-cluster-worker         Ready    <none>
devops-cluster-worker2        Ready    <none>
```

## Step 7: Deploy your first Nginx application

Create deployment:

bash

```bash
kubectl create deployment nginx --image=nginx
```

Check deployment:

bash

```bash
kubectl get deployments
```

Check pods:

bash

```bash
kubectl get pods
```

Expose the application:

bash

```bash
kubectl expose deployment nginx --port=80 --type=NodePort
```

Check service:

bash

```bash
kubectl get svc
```

Test locally on your Ubuntu instance:

bash

```bash
kubectl port-forward service/nginx 8080:80
```

Open another SSH terminal and execute:

bash

```bash
curl http://localhost:8080
```

You should receive the Nginx HTML response.

## Important: Check your OCI instance resources

If you're still using `VM.Standard.E2.1.Micro`, I recommend starting with a single-node Kind cluster. That shape has very limited memory for running multiple Kubernetes nodes.

For a three-node practice cluster, consider a larger instance with at least 4 GB RAM, preferably more.

Check your available resources:

bash

```bash
free -h
nproc
df -h
```

## Your Kubernetes learning roadmap

1. Pods and ReplicaSets
2. Deployments and Services
3. ConfigMaps and Secrets
4. Persistent Volumes
5. Namespaces and RBAC
6. Ingress Controller
7. Helm
8. Jenkins CI/CD with Kubernetes
9. Prometheus and Grafana

Next, run these three commands and share the output:

bash

```bash
free -h
docker --version
kind version
```

I'll help you choose the correct Kind cluster configuration for your OCI server.