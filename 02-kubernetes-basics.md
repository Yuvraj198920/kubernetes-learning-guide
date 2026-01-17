# 02 - Kubernetes Basics

This guide covers the fundamental concepts and objects in Kubernetes.

## Table of Contents

1. [Kubernetes Architecture](#1-kubernetes-architecture)
2. [Pods](#2-pods)
3. [Deployments](#3-deployments)
4. [Services](#4-services)
5. [Namespaces](#5-namespaces)
6. [ConfigMaps](#6-configmaps)
7. [Secrets](#7-secrets)
8. [Persistent Storage](#8-persistent-storage)
9. [Labels and Selectors](#9-labels-and-selectors)
10. [Essential kubectl Commands](#10-essential-kubectl-commands)

---

## 1. Kubernetes Architecture

### Core Components

```
┌─────────────────────────────────────────────────────────────┐
│                     KUBERNETES CLUSTER                       │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐   │
│  │              CONTROL PLANE (Master)                  │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │   │
│  │  │   API    │ │ Scheduler│ │Controller│ │  etcd  │ │   │
│  │  │  Server  │ │          │ │ Manager  │ │        │ │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └────────┘ │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   WORKER NODE(S)                     │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────────────────┐│   │
│  │  │  kubelet │ │kube-proxy│ │   Container Runtime  ││   │
│  │  └──────────┘ └──────────┘ │   (Docker/containerd)││   │
│  │                            └──────────────────────┘│   │
│  │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐                  │   │
│  │  │ Pod │ │ Pod │ │ Pod │ │ Pod │  ...             │   │
│  │  └─────┘ └─────┘ └─────┘ └─────┘                  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Key Concepts

| Component | Purpose |
|-----------|---------|
| **API Server** | Entry point for all REST commands |
| **etcd** | Key-value store for cluster data |
| **Scheduler** | Assigns pods to nodes |
| **Controller Manager** | Maintains desired state |
| **kubelet** | Agent running on each node |
| **kube-proxy** | Network proxy on each node |

---

## 2. Pods

A **Pod** is the smallest deployable unit in Kubernetes. It can contain one or more containers.

### Create Your First Pod

```yaml
# Save as: my-first-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-first-pod
  labels:
    app: nginx
    environment: learning
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

```bash
# Create the pod
kubectl apply -f my-first-pod.yaml

# Check pod status
kubectl get pods

# Get detailed info
kubectl describe pod my-first-pod

# View pod logs
kubectl logs my-first-pod

# Execute command inside pod
kubectl exec -it my-first-pod -- /bin/bash

# Delete pod
kubectl delete pod my-first-pod
```

### Multi-Container Pod

```yaml
# Save as: multi-container-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
    volumeMounts:
    - name: shared-data
      mountPath: /usr/share/nginx/html

  - name: content-generator
    image: busybox
    command: ["/bin/sh", "-c"]
    args:
      - while true; do
          echo "Hello from $(hostname) at $(date)" > /data/index.html;
          sleep 10;
        done
    volumeMounts:
    - name: shared-data
      mountPath: /data

  volumes:
  - name: shared-data
    emptyDir: {}
```

### Pod Lifecycle States

| State | Description |
|-------|-------------|
| **Pending** | Pod accepted but containers not created |
| **Running** | At least one container is running |
| **Succeeded** | All containers completed successfully |
| **Failed** | At least one container failed |
| **Unknown** | State cannot be determined |

---

## 3. Deployments

A **Deployment** manages Pods and ReplicaSets, providing:
- Declarative updates
- Rolling updates and rollbacks
- Scaling

### Create a Deployment

```yaml
# Save as: nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.24
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
```

```bash
# Create deployment
kubectl apply -f nginx-deployment.yaml

# Check deployment status
kubectl get deployments
kubectl get pods

# Scale deployment
kubectl scale deployment nginx-deployment --replicas=5

# Update image (triggers rolling update)
kubectl set image deployment/nginx-deployment nginx=nginx:1.25

# Check rollout status
kubectl rollout status deployment/nginx-deployment

# View rollout history
kubectl rollout history deployment/nginx-deployment

# Rollback to previous version
kubectl rollout undo deployment/nginx-deployment

# Rollback to specific revision
kubectl rollout undo deployment/nginx-deployment --to-revision=1

# Delete deployment
kubectl delete deployment nginx-deployment
```

### Deployment Strategy

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Max pods over desired count
      maxUnavailable: 0  # Max pods that can be unavailable
```

---

## 4. Services

A **Service** exposes Pods to network traffic. Pods are ephemeral; Services provide stable networking.

### Service Types

| Type | Description |
|------|-------------|
| **ClusterIP** | Internal cluster IP (default) |
| **NodePort** | Exposes on each node's IP at a static port |
| **LoadBalancer** | Cloud provider's load balancer |
| **ExternalName** | Maps to external DNS name |

### ClusterIP Service

```yaml
# Save as: nginx-service-clusterip.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - port: 80          # Service port
    targetPort: 80    # Container port
```

### NodePort Service

```yaml
# Save as: nginx-service-nodeport.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080   # Port on node (30000-32767)
```

### Access Services in Minikube

```bash
# Create service
kubectl apply -f nginx-service-nodeport.yaml

# Get service URL in Minikube
minikube service nginx-nodeport --url

# Or open in browser
minikube service nginx-nodeport
```

### LoadBalancer Service (with Minikube)

```yaml
# Save as: nginx-service-lb.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-lb
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

```bash
# In Minikube, use tunnel for LoadBalancer
minikube tunnel
# Keep this running in a separate terminal

# Then check the external IP
kubectl get svc nginx-lb
```

---

## 5. Namespaces

**Namespaces** provide virtual clusters within a physical cluster.

### Default Namespaces

| Namespace | Purpose |
|-----------|---------|
| **default** | Default for objects with no namespace |
| **kube-system** | System components |
| **kube-public** | Publicly readable resources |
| **kube-node-lease** | Node heartbeat data |

### Working with Namespaces

```bash
# List namespaces
kubectl get namespaces

# Create namespace
kubectl create namespace dev

# Or with YAML
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  labels:
    environment: development
EOF

# Get pods in specific namespace
kubectl get pods -n dev

# Get pods in all namespaces
kubectl get pods -A

# Set default namespace for kubectl
kubectl config set-context --current --namespace=dev

# Delete namespace (deletes all resources in it!)
kubectl delete namespace dev
```

### Deploy to Specific Namespace

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: dev    # Specify namespace here
spec:
  # ...
```

Or use `-n` flag:

```bash
kubectl apply -f deployment.yaml -n dev
```

---

## 6. ConfigMaps

**ConfigMaps** store non-sensitive configuration data as key-value pairs.

### Create ConfigMaps

```bash
# From literal values
kubectl create configmap app-config \
  --from-literal=DATABASE_HOST=mysql \
  --from-literal=DATABASE_PORT=3306

# From file
echo "DEBUG=true" > config.env
echo "LOG_LEVEL=info" >> config.env
kubectl create configmap app-config-file --from-file=config.env

# From directory
kubectl create configmap app-config-dir --from-file=./config/
```

### ConfigMap YAML

```yaml
# Save as: app-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  # Simple key-value
  DATABASE_HOST: mysql
  DATABASE_PORT: "3306"

  # Multi-line file content
  nginx.conf: |
    server {
      listen 80;
      server_name localhost;
      location / {
        root /usr/share/nginx/html;
      }
    }
```

### Use ConfigMap in Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
  - name: app
    image: nginx

    # As environment variables
    env:
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DATABASE_HOST

    # All keys as env vars
    envFrom:
    - configMapRef:
        name: app-config

    # As volume mount
    volumeMounts:
    - name: config-volume
      mountPath: /etc/nginx/conf.d

  volumes:
  - name: config-volume
    configMap:
      name: app-config
      items:
      - key: nginx.conf
        path: default.conf
```

---

## 7. Secrets

**Secrets** store sensitive data like passwords, tokens, and keys.

### Create Secrets

```bash
# From literal (base64 encoded automatically)
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=supersecret

# From file
kubectl create secret generic tls-cert \
  --from-file=tls.crt=./cert.pem \
  --from-file=tls.key=./key.pem
```

### Secret YAML

```yaml
# Save as: db-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  # Values must be base64 encoded
  username: YWRtaW4=       # echo -n 'admin' | base64
  password: c3VwZXJzZWNyZXQ=  # echo -n 'supersecret' | base64

# Or use stringData (plain text, encoded at creation)
---
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials-plain
type: Opaque
stringData:
  username: admin
  password: supersecret
```

### Use Secret in Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-secret
spec:
  containers:
  - name: app
    image: nginx

    # As environment variables
    env:
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password

    # As volume mount
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/secrets
      readOnly: true

  volumes:
  - name: secret-volume
    secret:
      secretName: db-credentials
```

---

## 8. Persistent Storage

### PersistentVolume (PV) and PersistentVolumeClaim (PVC)

```
┌─────────────────────────────────────────────────────┐
│                    CLUSTER                          │
│                                                     │
│  ┌─────────────┐         ┌─────────────┐           │
│  │     PVC     │ ──────▶ │     PV      │           │
│  │  (Request)  │  binds  │  (Storage)  │           │
│  └─────────────┘         └─────────────┘           │
│        ▲                        │                   │
│        │                        ▼                   │
│  ┌─────────────┐         ┌─────────────┐           │
│  │     Pod     │         │   Actual    │           │
│  │   (Uses)    │         │   Disk      │           │
│  └─────────────┘         └─────────────┘           │
└─────────────────────────────────────────────────────┘
```

### Create PersistentVolume

```yaml
# Save as: pv.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /data/my-pv
```

### Create PersistentVolumeClaim

```yaml
# Save as: pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: manual
```

### Use PVC in Pod

```yaml
# Save as: pod-with-pvc.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-with-storage
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: my-pvc
```

### Minikube Storage

Minikube provides a default StorageClass:

```yaml
# Save as: pvc-dynamic.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  # Uses default storage class - no need to create PV manually
```

---

## 9. Labels and Selectors

**Labels** are key-value pairs attached to objects. **Selectors** filter objects by labels.

### Add Labels

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: web
    environment: production
    tier: frontend
    version: v1.0.0
spec:
  containers:
  - name: nginx
    image: nginx
```

### Query by Labels

```bash
# Show labels
kubectl get pods --show-labels

# Filter by label
kubectl get pods -l app=web
kubectl get pods -l environment=production
kubectl get pods -l 'environment in (production, staging)'
kubectl get pods -l app=web,tier=frontend

# Not equal
kubectl get pods -l environment!=production
```

### Selector in Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web           # Matches pods with app=web
    tier: frontend     # AND tier=frontend
  ports:
  - port: 80
```

---

## 10. Essential kubectl Commands

### Viewing Resources

```bash
# Get resources
kubectl get pods
kubectl get pods -o wide          # More info
kubectl get pods -o yaml          # Full YAML
kubectl get pods -o json          # Full JSON
kubectl get all                   # All resources
kubectl get all -A                # All namespaces

# Describe (detailed info)
kubectl describe pod <pod-name>
kubectl describe deployment <deployment-name>
kubectl describe service <service-name>

# Watch (real-time updates)
kubectl get pods -w
```

### Creating/Updating Resources

```bash
# Create from file
kubectl apply -f manifest.yaml

# Create from stdin
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: test
spec:
  containers:
  - name: nginx
    image: nginx
EOF

# Edit running resource
kubectl edit deployment nginx-deployment
```

### Deleting Resources

```bash
# Delete by name
kubectl delete pod my-pod

# Delete by file
kubectl delete -f manifest.yaml

# Delete by label
kubectl delete pods -l app=web

# Delete all pods in namespace
kubectl delete pods --all -n dev
```

### Debugging

```bash
# View logs
kubectl logs <pod-name>
kubectl logs <pod-name> -c <container-name>  # Multi-container
kubectl logs <pod-name> --previous           # Previous instance
kubectl logs <pod-name> -f                   # Follow/stream

# Execute commands
kubectl exec -it <pod-name> -- /bin/bash
kubectl exec <pod-name> -- ls /app

# Port forward
kubectl port-forward pod/<pod-name> 8080:80
kubectl port-forward svc/<service-name> 8080:80

# Copy files
kubectl cp <pod-name>:/path/to/file ./local-file
kubectl cp ./local-file <pod-name>:/path/to/file
```

### Resource Management

```bash
# View resource usage
kubectl top nodes
kubectl top pods

# View events
kubectl get events --sort-by='.lastTimestamp'

# View API resources
kubectl api-resources
```

---

## Practice Exercise

Let's put it all together:

```bash
# 1. Create namespace
kubectl create namespace practice

# 2. Create ConfigMap
kubectl create configmap web-config \
  --from-literal=GREETING="Hello from Kubernetes!" \
  -n practice

# 3. Create Deployment
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: practice
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        envFrom:
        - configMapRef:
            name: web-config
EOF

# 4. Create Service
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: practice
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    nodePort: 30000
EOF

# 5. Test
kubectl get all -n practice
minikube service web-service -n practice --url

# 6. Clean up
kubectl delete namespace practice
```

---

## Next Steps

You now understand Kubernetes fundamentals! Continue to:

➡️ [03-helm-charts.md](03-helm-charts.md) - Learn Helm package management

---

## Quick Reference Card

```
┌────────────────────────────────────────────────────────────┐
│                 KUBERNETES QUICK REFERENCE                  │
├────────────────────────────────────────────────────────────┤
│ PODS                                                        │
│   kubectl get pods [-n namespace] [-o wide]                │
│   kubectl describe pod <name>                              │
│   kubectl logs <pod> [-c container] [-f]                   │
│   kubectl exec -it <pod> -- /bin/bash                      │
├────────────────────────────────────────────────────────────┤
│ DEPLOYMENTS                                                 │
│   kubectl get deployments                                   │
│   kubectl scale deployment <name> --replicas=N             │
│   kubectl rollout status/history/undo deployment/<name>    │
├────────────────────────────────────────────────────────────┤
│ SERVICES                                                    │
│   kubectl get svc                                           │
│   kubectl expose deployment <name> --port=80 --type=NodePort│
│   kubectl port-forward svc/<name> 8080:80                  │
├────────────────────────────────────────────────────────────┤
│ GENERAL                                                     │
│   kubectl apply -f <file.yaml>                             │
│   kubectl delete -f <file.yaml>                            │
│   kubectl get all -A                                        │
│   kubectl config set-context --current --namespace=<ns>    │
└────────────────────────────────────────────────────────────┘
```
