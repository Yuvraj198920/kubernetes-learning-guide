# 01 - Mac Setup for Kubernetes Learning

This guide covers setting up your MacBook Pro M3 with Samsung T9 SSD for Kubernetes development.

## Table of Contents

1. [Prepare Samsung T9 SSD](#1-prepare-samsung-t9-ssd)
2. [Install Homebrew](#2-install-homebrew)
3. [Install Docker Desktop](#3-install-docker-desktop)
4. [Configure Docker to Use SSD](#4-configure-docker-to-use-ssd)
5. [Install Minikube](#5-install-minikube)
6. [Install kubectl](#6-install-kubectl)
7. [Install Additional Tools](#7-install-additional-tools)
8. [Verify Installation](#8-verify-installation)
9. [Troubleshooting](#9-troubleshooting)

---

## 1. Prepare Samsung T9 SSD

### Format the SSD (if needed)

1. Connect Samsung T9 SSD to your Mac
2. Open **Disk Utility** (Cmd + Space, type "Disk Utility")
3. Select your Samsung T9 in the sidebar
4. Click **Erase**
5. Configure:
   - **Name**: `K8S-LAB` (or any name you prefer)
   - **Format**: APFS
   - **Scheme**: GUID Partition Map
6. Click **Erase**

### Create Directory Structure

```bash
# Create directories on SSD (adjust path if your SSD mounts differently)
mkdir -p /Volumes/K8S-LAB/docker
mkdir -p /Volumes/K8S-LAB/minikube
mkdir -p /Volumes/K8S-LAB/projects
```

### Verify SSD is Mounted

```bash
# Check if SSD is mounted
ls /Volumes/K8S-LAB

# Check available space
df -h /Volumes/K8S-LAB
```

---

## 2. Install Homebrew

Homebrew is the package manager for macOS. If you don't have it:

```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After installation, add Homebrew to your PATH (the installer will show these commands):

```bash
# Add to ~/.zprofile (for Apple Silicon Macs)
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Verify installation:

```bash
brew --version
# Should show: Homebrew 4.x.x
```

---

## 3. Install Docker Desktop

### Option A: Download from Website (Recommended)

1. Go to [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)
2. Download the **Apple Silicon** version
3. Open the `.dmg` file and drag Docker to Applications
4. Launch Docker Desktop from Applications
5. Complete the setup wizard

### Option B: Install via Homebrew

```bash
brew install --cask docker
```

Then launch Docker Desktop from Applications.

### Verify Docker Installation

```bash
# Check Docker version
docker --version
# Should show: Docker version 24.x.x or higher

# Test Docker is running
docker run hello-world
```

---

## 4. Configure Docker to Use SSD

Moving Docker data to your SSD keeps your internal drive clean and extends its life.

### Move Docker Data Directory

1. **Stop Docker Desktop** (click Docker icon in menu bar → Quit)

2. **Move existing Docker data** (if any):
```bash
# Check if Docker data exists
ls ~/Library/Containers/com.docker.docker

# Move to SSD
mv ~/Library/Containers/com.docker.docker /Volumes/K8S-LAB/docker/

# Create symlink
ln -s /Volumes/K8S-LAB/docker/com.docker.docker ~/Library/Containers/com.docker.docker
```

3. **Start Docker Desktop**

### Alternative: Use Docker Desktop Settings

1. Open Docker Desktop
2. Go to **Settings** (gear icon)
3. Select **Resources** → **Advanced**
4. Look for **Disk image location**
5. Click **Browse** and select `/Volumes/K8S-LAB/docker/`
6. Click **Apply & Restart**

### Verify Docker Uses SSD

```bash
# Pull a test image
docker pull nginx

# Check where data is stored
ls -la /Volumes/K8S-LAB/docker/
```

---

## 5. Install Minikube

Minikube runs a local Kubernetes cluster on your Mac.

### Install Minikube

```bash
brew install minikube
```

### Configure Minikube to Use SSD

```bash
# Set Minikube home to SSD
echo 'export MINIKUBE_HOME=/Volumes/K8S-LAB/minikube' >> ~/.zshrc
source ~/.zshrc

# Verify
echo $MINIKUBE_HOME
```

### Start Minikube

```bash
# Start with Docker driver (recommended for M3)
minikube start --driver=docker

# Or with more resources
minikube start --driver=docker --cpus=4 --memory=8192
```

### Useful Minikube Commands

```bash
# Check status
minikube status

# Stop cluster (preserves data)
minikube stop

# Delete cluster (removes everything)
minikube delete

# Access Kubernetes dashboard
minikube dashboard

# Get Minikube IP
minikube ip
```

---

## 6. Install kubectl

kubectl is the command-line tool for Kubernetes.

```bash
# Install kubectl
brew install kubectl

# Verify installation
kubectl version --client

# Should show:
# Client Version: v1.x.x
```

### Configure kubectl Autocompletion

```bash
# Add to ~/.zshrc
echo 'source <(kubectl completion zsh)' >> ~/.zshrc
echo 'alias k=kubectl' >> ~/.zshrc
echo 'complete -F __start_kubectl k' >> ~/.zshrc
source ~/.zshrc
```

Now you can use `k` instead of `kubectl`:

```bash
k get pods
k get nodes
```

---

## 7. Install Additional Tools

### Helm (Package Manager)

```bash
brew install helm

# Verify
helm version
```

### k9s (Terminal UI)

k9s is an amazing terminal-based UI for managing Kubernetes:

```bash
brew install k9s

# Launch (after starting minikube)
k9s
```

### kubectx & kubens (Context Switching)

```bash
brew install kubectx

# Switch contexts
kubectx minikube

# Switch namespaces
kubens default
```

### Lens (Optional GUI)

If you prefer a graphical interface:

```bash
brew install --cask lens
```

### jq (JSON Processing)

```bash
brew install jq

# Example usage
kubectl get pods -o json | jq '.items[].metadata.name'
```

### yq (YAML Processing)

```bash
brew install yq
```

---

## 8. Verify Installation

Run this verification script:

```bash
#!/bin/bash
echo "=== Checking Installation ==="

echo -n "Homebrew: "
brew --version | head -1

echo -n "Docker: "
docker --version

echo -n "Minikube: "
minikube version | head -1

echo -n "kubectl: "
kubectl version --client --short 2>/dev/null || kubectl version --client | head -1

echo -n "Helm: "
helm version --short

echo -n "k9s: "
k9s version | head -1

echo ""
echo "=== Checking Minikube Status ==="
minikube status

echo ""
echo "=== Checking Kubernetes ==="
kubectl cluster-info
kubectl get nodes
```

### Expected Output

```
=== Checking Installation ===
Homebrew: Homebrew 4.x.x
Docker: Docker version 24.x.x
Minikube: minikube version: v1.x.x
kubectl: Client Version: v1.x.x
Helm: v3.x.x
k9s: Version: v0.x.x

=== Checking Minikube Status ===
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured

=== Checking Kubernetes ===
Kubernetes control plane is running at https://127.0.0.1:xxxxx
CoreDNS is running at https://127.0.0.1:xxxxx/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   Xm    v1.x.x
```

---

## 9. Troubleshooting

### Minikube Won't Start

**Problem**: `minikube start` fails

**Solutions**:
```bash
# Delete and recreate
minikube delete
minikube start --driver=docker

# Check Docker is running
docker ps

# Try with hyperkit driver instead
brew install hyperkit
minikube start --driver=hyperkit
```

### Docker Desktop Not Starting

**Problem**: Docker Desktop hangs or crashes

**Solutions**:
1. Quit Docker Desktop completely
2. Remove Docker data: `rm -rf ~/Library/Containers/com.docker.docker`
3. Restart Mac
4. Launch Docker Desktop again

### SSD Not Mounting Automatically

**Problem**: SSD doesn't mount on startup

**Solution**: macOS should auto-mount, but if not:
```bash
# Check if SSD is detected
diskutil list

# Mount manually
diskutil mount /dev/diskXsY  # Replace X and Y with actual numbers
```

### kubectl Can't Connect

**Problem**: `kubectl get nodes` fails with connection refused

**Solutions**:
```bash
# Check Minikube is running
minikube status

# If not running, start it
minikube start

# Update kubectl context
minikube update-context
```

### Out of Disk Space

**Problem**: Docker/Minikube complains about disk space

**Solutions**:
```bash
# Clean Docker
docker system prune -a

# Clean Minikube
minikube delete --purge

# Check SSD space
df -h /Volumes/K8S-LAB
```

---

## Next Steps

Your Mac is now set up for Kubernetes development! Continue to:

➡️ [02-kubernetes-basics.md](02-kubernetes-basics.md) - Learn Kubernetes fundamentals

---

## Quick Reference

| Command | Description |
|---------|-------------|
| `minikube start` | Start local cluster |
| `minikube stop` | Stop cluster (preserves data) |
| `minikube delete` | Delete cluster |
| `minikube dashboard` | Open web dashboard |
| `kubectl get nodes` | List cluster nodes |
| `kubectl get pods -A` | List all pods |
| `k9s` | Launch terminal UI |
| `docker system prune -a` | Clean Docker data |
