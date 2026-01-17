# 06 - OpenEO Local Deployment

Deploy the OpenEO stack on your local Minikube cluster. This is the same stack you've been working with at EURAC!

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Architecture Overview](#2-architecture-overview)
3. [Deploy Supporting Services](#3-deploy-supporting-services)
4. [Deploy OpenEO ArgoWorkflows](#4-deploy-openeo-argoworkflows)
5. [Configure Ingress and TLS](#5-configure-ingress-and-tls)
6. [Testing the Deployment](#6-testing-the-deployment)
7. [Customization](#7-customization)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Prerequisites

Before starting, ensure you have:

```bash
# Minikube running with sufficient resources
minikube start --cpus=4 --memory=8192 --disk-size=50g

# Required addons
minikube addons enable ingress
minikube addons enable storage-provisioner

# Helm installed
helm version

# kubectl configured
kubectl cluster-info
```

### Resource Requirements

| Component | CPU | Memory | Storage |
|-----------|-----|--------|---------|
| Redis | 100m | 128Mi | - |
| Argo Workflows | 200m | 256Mi | - |
| OpenEO API | 500m | 512Mi | - |
| OpenEO Executor | 1000m | 2Gi | - |
| **Total Minimum** | **2 CPU** | **4GB** | **10GB** |

---

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        INTERNET                             │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    INGRESS (NGINX)                          │
│              openeo.local / *.well-known                    │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    OpenEO API                               │
│            (FastAPI-based backend)                          │
└─────────────────────────────────────────────────────────────┘
                            │
         ┌──────────────────┼──────────────────┐
         ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│      Redis      │ │  Argo Workflows │ │    STAC API     │
│  (Job Queue)    │ │  (Job Executor) │ │  (Data Catalog) │
└─────────────────┘ └─────────────────┘ └─────────────────┘
                            │
                            ▼
                    ┌─────────────────┐
                    │  Argo Executor  │
                    │  (Process Jobs) │
                    └─────────────────┘
```

---

## 3. Deploy Supporting Services

### Step 1: Create Namespace

```bash
kubectl create namespace openeo
```

### Step 2: Deploy Redis

```yaml
# Save as: openeo-local/redis.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: openeo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        ports:
        - containerPort: 6379
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
        volumeMounts:
        - name: redis-data
          mountPath: /data
      volumes:
      - name: redis-data
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: openeo
spec:
  selector:
    app: redis
  ports:
  - port: 6379
    targetPort: 6379
```

```bash
kubectl apply -f openeo-local/redis.yaml
```

### Step 3: Deploy Argo Workflows

```bash
# Add Argo Helm repo
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

# Install Argo Workflows
helm install argo-workflows argo/argo-workflows \
  --namespace openeo \
  --set server.enabled=true \
  --set controller.workflowNamespaces="{openeo}" \
  --set controller.containerRuntimeExecutor=emissary
```

Verify Argo is running:

```bash
kubectl get pods -n openeo -l app.kubernetes.io/name=argo-workflows
```

---

## 4. Deploy OpenEO ArgoWorkflows

### Option A: Using Helm Chart (Recommended)

```bash
# Clone the EOEPCA repository (if not already)
git clone https://github.com/EOEPCA/helm-charts.git
cd helm-charts

# Or use the Helm repo directly
helm repo add eoepca https://eoepca.github.io/helm-charts/
helm repo update
```

Create values file:

```yaml
# Save as: openeo-local/openeo-values.yaml
replicaCount: 1

image:
  repository: ghcr.io/eodcgmbh/openeo-argoworkflows
  tag: api-2025.5.1

env:
  API_DNS: openeo.local
  API_TLS: "false"
  API_TITLE: "OpenEO Local"
  API_DESCRIPTION: "Local OpenEO deployment for learning"
  OPENEO_VERSION: "1.1.0"

  # STAC API (using public EODC STAC)
  STAC_API_URL: "https://stac.eodc.eu/api/v1"

  # Redis connection
  CACHE_TYPE: "redis"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"

  # Argo Workflows
  ARGO_WORKFLOWS_SERVER: "http://argo-workflows-server:2746"

  # OIDC (disabled for local testing)
  OIDC_URL: ""
  OIDC_ORGANISATION: ""

service:
  type: ClusterIP
  port: 8000

resources:
  requests:
    cpu: 200m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: openeo.local
      paths:
        - path: /openeo
          pathType: Prefix
        - path: /.well-known
          pathType: Prefix
```

Install OpenEO:

```bash
# If using EOEPCA Helm chart
helm install openeo eoepca/openeo-argoworkflows \
  --namespace openeo \
  -f openeo-local/openeo-values.yaml

# Or install directly from values
# (See Option B below for manual deployment)
```

### Option B: Manual Deployment

If you prefer to understand each component:

```yaml
# Save as: openeo-local/openeo-api.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: openeo-config
  namespace: openeo
data:
  API_DNS: "openeo.local"
  API_TLS: "false"
  API_TITLE: "OpenEO Local"
  API_DESCRIPTION: "Local OpenEO deployment for learning"
  OPENEO_VERSION: "1.1.0"
  STAC_API_URL: "https://stac.eodc.eu/api/v1"
  CACHE_TYPE: "redis"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openeo-api
  namespace: openeo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: openeo-api
  template:
    metadata:
      labels:
        app: openeo-api
    spec:
      containers:
      - name: api
        image: ghcr.io/eodcgmbh/openeo-argoworkflows:api-2025.5.1
        ports:
        - containerPort: 8000
        envFrom:
        - configMapRef:
            name: openeo-config
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        readinessProbe:
          httpGet:
            path: /openeo/1.1.0/
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /openeo/1.1.0/
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: openeo-api
  namespace: openeo
spec:
  selector:
    app: openeo-api
  ports:
  - port: 8000
    targetPort: 8000
```

```bash
kubectl apply -f openeo-local/openeo-api.yaml
```

---

## 5. Configure Ingress and TLS

### Create Self-Signed Certificate

```yaml
# Save as: openeo-local/tls.yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: openeo-cert
  namespace: openeo
spec:
  secretName: openeo-tls
  duration: 8760h
  renewBefore: 720h
  subject:
    organizations:
      - Local Development
  commonName: openeo.local
  dnsNames:
    - openeo.local
    - "*.openeo.local"
  issuerRef:
    name: selfsigned-issuer
    kind: ClusterIssuer
```

### Create Ingress

```yaml
# Save as: openeo-local/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: openeo-ingress
  namespace: openeo
  annotations:
    nginx.ingress.kubernetes.io/cors-allow-headers: "DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Authorization"
    nginx.ingress.kubernetes.io/cors-allow-methods: "GET, POST, PUT, DELETE, OPTIONS"
    nginx.ingress.kubernetes.io/cors-allow-origin: "*"
    nginx.ingress.kubernetes.io/enable-cors: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - openeo.local
    secretName: openeo-tls
  rules:
  - host: openeo.local
    http:
      paths:
      - path: /openeo
        pathType: Prefix
        backend:
          service:
            name: openeo-api
            port:
              number: 8000
      - path: /.well-known
        pathType: Prefix
        backend:
          service:
            name: openeo-api
            port:
              number: 8000
```

```bash
kubectl apply -f openeo-local/tls.yaml
kubectl apply -f openeo-local/ingress.yaml
```

### Update /etc/hosts

```bash
echo "$(minikube ip) openeo.local" | sudo tee -a /etc/hosts
```

---

## 6. Testing the Deployment

### Verify All Components

```bash
# Check all pods
kubectl get pods -n openeo

# Expected output:
# NAME                              READY   STATUS    RESTARTS   AGE
# argo-workflows-controller-xxx     1/1     Running   0          5m
# argo-workflows-server-xxx         1/1     Running   0          5m
# openeo-api-xxx                    1/1     Running   0          2m
# redis-xxx                         1/1     Running   0          5m
```

### Test API Endpoints

```bash
# Well-known endpoint
curl -k https://openeo.local/.well-known/openeo

# API capabilities
curl -k https://openeo.local/openeo/1.1.0/

# Collections (from STAC API)
curl -k https://openeo.local/openeo/1.1.0/collections | jq '.collections | length'

# Processes
curl -k https://openeo.local/openeo/1.1.0/processes | jq '.processes | length'
```

### Test with Python Client

```python
# Save as: test_openeo.py
import openeo

# Connect to local OpenEO
connection = openeo.connect("https://openeo.local")

# List collections
collections = connection.list_collections()
print(f"Available collections: {len(collections)}")

# List processes
processes = connection.list_processes()
print(f"Available processes: {len(processes)}")

# Show specific collection
sentinel2 = connection.describe_collection("SENTINEL2_L2A")
print(f"Sentinel-2 description: {sentinel2.get('description', 'N/A')[:100]}...")
```

```bash
# Install openeo client
pip install openeo

# Run test (ignore SSL verification for self-signed cert)
CURL_CA_BUNDLE="" python test_openeo.py
```

### Test with Web Editor

1. Open https://editor.openeo.org
2. Enter server URL: `https://openeo.local`
3. Accept the certificate warning
4. Browse collections and processes

---

## 7. Customization

### Use Different STAC API

```bash
# Update ConfigMap
kubectl patch configmap openeo-config -n openeo --type merge \
  -p '{"data":{"STAC_API_URL":"https://your-stac-api.com/api"}}'

# Restart deployment
kubectl rollout restart deployment/openeo-api -n openeo
```

### Enable Authentication

For local Keycloak:

```bash
# Deploy Keycloak
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install keycloak bitnami/keycloak \
  --namespace openeo \
  --set auth.adminUser=admin \
  --set auth.adminPassword=admin123

# Update OpenEO config
kubectl patch configmap openeo-config -n openeo --type merge \
  -p '{"data":{
    "OIDC_URL":"http://keycloak:8080/realms/openeo",
    "OIDC_ORGANISATION":"openeo"
  }}'
```

### Increase Resources

```bash
# Scale API replicas
kubectl scale deployment openeo-api -n openeo --replicas=3

# Update resource limits
kubectl patch deployment openeo-api -n openeo --type='json' \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/resources/limits/memory","value":"1Gi"}]'
```

### Persistent Redis

```yaml
# Save as: openeo-local/redis-persistent.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-pvc
  namespace: openeo
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
# Update Redis deployment to use PVC
# Add to volumes:
#   - name: redis-data
#     persistentVolumeClaim:
#       claimName: redis-pvc
```

---

## 8. Troubleshooting

### Pod Not Starting

```bash
# Check pod status
kubectl describe pod -n openeo <pod-name>

# Check events
kubectl get events -n openeo --sort-by='.lastTimestamp'

# Check logs
kubectl logs -n openeo <pod-name>
```

### API Not Responding

```bash
# Check if service has endpoints
kubectl get endpoints -n openeo openeo-api

# Test from inside cluster
kubectl run debug --rm -it --image=curlimages/curl -- \
  curl http://openeo-api.openeo.svc.cluster.local:8000/openeo/1.1.0/

# Check ingress
kubectl describe ingress -n openeo openeo-ingress
```

### Collections Not Loading

```bash
# Check STAC API connectivity from pod
kubectl exec -n openeo deployment/openeo-api -- \
  curl -s https://stac.eodc.eu/api/v1 | head -100

# Check environment variables
kubectl exec -n openeo deployment/openeo-api -- env | grep STAC
```

### Memory Issues

```bash
# Check resource usage
kubectl top pods -n openeo

# Increase Minikube resources
minikube stop
minikube start --cpus=4 --memory=8192
```

### Common Fixes

```bash
# Restart all deployments
kubectl rollout restart deployment -n openeo

# Delete and recreate namespace (nuclear option)
kubectl delete namespace openeo
kubectl create namespace openeo
# Re-apply all manifests
```

---

## Comparison: Local vs EURAC Deployment

| Aspect | Local (Minikube) | EURAC (MicroK8s) |
|--------|------------------|------------------|
| **Cluster** | Single-node | Single-node |
| **Resources** | 4 CPU, 8GB RAM | More resources |
| **Storage** | Dynamic provisioner | Host path |
| **Ingress** | Minikube addon | MicroK8s addon |
| **TLS** | Self-signed | Self-signed (soon Let's Encrypt) |
| **OIDC** | Optional/Local | EURAC Keycloak |
| **STAC API** | Public (EODC) | Public (EODC) |
| **Access** | localhost only | Network accessible |

---

## What You've Learned

Congratulations! Through this guide series, you've learned:

1. **Kubernetes Fundamentals**
   - Pods, Deployments, Services
   - ConfigMaps, Secrets
   - Persistent Storage

2. **Helm Package Management**
   - Using public charts
   - Creating custom charts
   - Managing releases

3. **Ingress & TLS**
   - NGINX Ingress Controller
   - cert-manager
   - Self-signed certificates

4. **Real-World Application**
   - OpenEO architecture
   - Microservices deployment
   - Troubleshooting

---

## Next Steps

- Set up monitoring with Prometheus/Grafana
- Implement CI/CD pipeline
- Explore Kubernetes operators
- Learn about service mesh (Istio)
- Deploy on cloud Kubernetes (EKS, GKE, AKS)

---

## Clean Up

```bash
# Delete OpenEO namespace
kubectl delete namespace openeo

# Stop Minikube (preserves data)
minikube stop

# Delete Minikube cluster (removes everything)
minikube delete
```

---

## Resources

- [OpenEO Documentation](https://openeo.org/documentation/)
- [OpenEO Python Client](https://open-eo.github.io/openeo-python-client/)
- [EOEPCA GitHub](https://github.com/EOEPCA)
- [Argo Workflows](https://argoproj.github.io/argo-workflows/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
