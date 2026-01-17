# Zero Downtime K8s

Examples of Kubernetes deployment strategies that minimize or eliminate downtime during releases. Includes blue/green, rolling update, and canary (Argo Rollouts) workflows.

## Repository layout

- `blue-green-deployment/`: Blue/green deployment manifests
- `rolling-deployment/`: Rolling update manifests
- `canary-argo-deployment/`: Canary deployment manifests (Argo Rollouts)

## Target environment

- Platform: AWS EC2 (Ubuntu 24.04)
- Cluster type: Single-node Kubernetes via `kubeadm`
- Images:
  - `aq496/zero-downtime-app:v1`
  - `aq496/zero-downtime-app:v2`

## 1) EC2 and Kubernetes setup

### 1.1 Create EC2 instance

- Ubuntu 24.04
- Instance type: >= 2 GB RAM (kubeadm preflight requires ~1.7 GB+)
- Security Group inbound:
  - SSH: TCP 22
  - NodePorts: TCP 30000-32767
- Outbound: allow all

### 1.2 Connect

```bash
ssh -i <key>.pem ubuntu@EC2_PUBLIC_IP
```

### 1.3 Install container runtime (Docker + containerd)

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
newgrp docker

sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
```

### 1.4 Install Kubernetes tools (Ubuntu 24.04)

```bash
sudo apt install -y curl ca-certificates gnupg
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### 1.5 Preflight fixes before `kubeadm init`

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

sudo modprobe br_netfilter
sudo modprobe overlay
echo -e "br_netfilter\noverlay" | sudo tee /etc/modules-load.d/k8s.conf

cat <<SYSCTL | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.ip_forward=1
SYSCTL

sudo sysctl --system
sudo systemctl restart containerd
sudo systemctl restart kubelet
```

### 1.6 Initialize cluster

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
kubectl taint nodes --all node-role.kubernetes.io/control-plane-

kubectl get nodes
kubectl get pods -A
```

### 1.7 Pull test images

```bash
docker pull aq496/zero-downtime-app:v1
docker pull aq496/zero-downtime-app:v2
```

## 2) Blue/green deployment

```bash
kubectl apply -f blue-green-deployment/

kubectl get pods
kubectl get svc
kubectl get endpoints web-service
```

Test:

```bash
curl -s http://EC2_PUBLIC_IP:30007
```

Switch traffic from blue to green:

```bash
kubectl patch svc web-service -p '{"spec":{"selector":{"app":"web","color":"green"}}}'
```

## 3) Rolling update deployment

```bash
kubectl apply -f rolling-deployment/

kubectl get pods
kubectl get svc
curl -s http://EC2_PUBLIC_IP:30008
```

Trigger update v1 -> v2:

```bash
kubectl set image deployment/web-rolling web=aq496/zero-downtime-app:v2
kubectl rollout status deployment/web-rolling
kubectl get pods -w
```

## 4) Canary deployment with Argo Rollouts

### 4.1 Install Argo Rollouts

```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts \
  -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
kubectl get pods -n argo-rollouts
```

Optional CLI:

```bash
curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
chmod +x kubectl-argo-rollouts-linux-amd64
sudo mv kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
kubectl argo rollouts version
```

### 4.2 Apply canary manifests

```bash
kubectl apply -f canary-argo-deployment/

kubectl get rollout
kubectl get svc
curl -s http://EC2_PUBLIC_IP:30009
```

Trigger update v1 -> v2:

```bash
kubectl argo rollouts set image web-canary web=aq496/zero-downtime-app:v2
kubectl argo rollouts get rollout web-canary --watch
```

## How zero downtime is achieved

- Readiness probes only send traffic to healthy pods.
- Blue/green keeps both versions running; Service selector switch is instantaneous.
- Rolling update uses `maxUnavailable: 0` and `maxSurge: 1` to keep capacity during updates.
- Canary shifts traffic in stages with pauses to verify before continuing.

## Ports

- Blue/green: 30007
- Rolling: 30008
- Canary: 30009
- NodePort range: 30000-32767
