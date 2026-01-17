# 04 - Ingress and TLS

This guide covers exposing applications via Ingress controllers and securing them with TLS certificates.

## Table of Contents

1. [Understanding Ingress](#1-understanding-ingress)
2. [Setting Up Ingress Controller](#2-setting-up-ingress-controller)
3. [Creating Ingress Resources](#3-creating-ingress-resources)
4. [Path-Based Routing](#4-path-based-routing)
5. [Host-Based Routing](#5-host-based-routing)
6. [TLS and HTTPS](#6-tls-and-https)
7. [cert-manager](#7-cert-manager)
8. [Self-Signed Certificates](#8-self-signed-certificates)
9. [Let's Encrypt Certificates](#9-lets-encrypt-certificates)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Understanding Ingress

### Why Ingress?

Without Ingress:
```
Internet → NodePort/LoadBalancer → Service → Pods
                ↓
    Each service needs its own port/IP
    No URL-based routing
    No SSL termination
```

With Ingress:
```
Internet → Ingress Controller → Ingress Rules → Services → Pods
                ↓
    Single entry point (port 80/443)
    URL-based routing (path, hostname)
    SSL/TLS termination
    Load balancing
```

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        INTERNET                             │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              INGRESS CONTROLLER (NGINX)                     │
│         Listens on port 80 (HTTP) and 443 (HTTPS)          │
└─────────────────────────────────────────────────────────────┘
                            │
         ┌──────────────────┼──────────────────┐
         ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  Ingress Rule   │ │  Ingress Rule   │ │  Ingress Rule   │
│  api.local/v1   │ │  web.local/     │ │  admin.local/   │
└─────────────────┘ └─────────────────┘ └─────────────────┘
         │                  │                  │
         ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  API Service    │ │  Web Service    │ │  Admin Service  │
│    (ClusterIP)  │ │    (ClusterIP)  │ │    (ClusterIP)  │
└─────────────────┘ └─────────────────┘ └─────────────────┘
         │                  │                  │
         ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│      Pods       │ │      Pods       │ │      Pods       │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

---

## 2. Setting Up Ingress Controller

### Enable Ingress in Minikube

```bash
# Enable NGINX Ingress Controller
minikube addons enable ingress

# Verify it's running
kubectl get pods -n ingress-nginx

# Should show:
# NAME                                        READY   STATUS
# ingress-nginx-controller-xxxxx              1/1     Running
```

### Alternative: Install via Helm

```bash
# Add NGINX Ingress repo
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace

# Verify
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

### Get Ingress IP

```bash
# Minikube
minikube ip

# Or use tunnel for LoadBalancer
minikube tunnel
# Keep running in separate terminal
```

---

## 3. Creating Ingress Resources

### Basic Ingress

First, create a sample deployment and service:

```yaml
# Save as: sample-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
      - name: hello
        image: hashicorp/http-echo
        args:
          - "-text=Hello from Kubernetes!"
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: hello-service
spec:
  selector:
    app: hello
  ports:
  - port: 80
    targetPort: 5678
```

Now create the Ingress:

```yaml
# Save as: hello-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hello-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /hello
        pathType: Prefix
        backend:
          service:
            name: hello-service
            port:
              number: 80
```

```bash
# Apply
kubectl apply -f sample-app.yaml
kubectl apply -f hello-ingress.yaml

# Test
curl http://$(minikube ip)/hello
```

---

## 4. Path-Based Routing

Route different paths to different services:

```yaml
# Save as: path-routing.yaml

# Deploy multiple apps
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
      - name: api
        image: hashicorp/http-echo
        args: ["-text=API Response"]
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api
  ports:
  - port: 80
    targetPort: 5678
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: hashicorp/http-echo
        args: ["-text=Web Response"]
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 5678
---
# Ingress with path routing
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

```bash
kubectl apply -f path-routing.yaml

# Test
curl http://$(minikube ip)/api   # Returns "API Response"
curl http://$(minikube ip)/web   # Returns "Web Response"
```

### Path Types

| Type | Description |
|------|-------------|
| `Exact` | Matches path exactly |
| `Prefix` | Matches based on URL path prefix |
| `ImplementationSpecific` | Depends on IngressClass |

---

## 5. Host-Based Routing

Route different hostnames to different services:

```yaml
# Save as: host-routing.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-ingress
spec:
  ingressClassName: nginx
  rules:
  # First host
  - host: api.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
  # Second host
  - host: web.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

```bash
kubectl apply -f host-routing.yaml

# Add to /etc/hosts (replace with your minikube IP)
echo "$(minikube ip) api.local web.local" | sudo tee -a /etc/hosts

# Test
curl http://api.local   # Routes to api-service
curl http://web.local   # Routes to web-service
```

---

## 6. TLS and HTTPS

### Manual TLS Configuration

Create a self-signed certificate:

```bash
# Generate private key and certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=myapp.local/O=MyOrg"

# Create Kubernetes secret
kubectl create secret tls myapp-tls \
  --key tls.key \
  --cert tls.crt
```

Use TLS in Ingress:

```yaml
# Save as: tls-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.local
    secretName: myapp-tls
  rules:
  - host: myapp.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

```bash
kubectl apply -f tls-ingress.yaml

# Add to hosts file
echo "$(minikube ip) myapp.local" | sudo tee -a /etc/hosts

# Test (use -k to accept self-signed cert)
curl -k https://myapp.local
```

---

## 7. cert-manager

cert-manager automates certificate management in Kubernetes.

### Install cert-manager

```bash
# Via Helm
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true

# Verify
kubectl get pods -n cert-manager
```

### cert-manager Components

| Component | Purpose |
|-----------|---------|
| **Issuer** | Namespace-scoped certificate issuer |
| **ClusterIssuer** | Cluster-wide certificate issuer |
| **Certificate** | Represents a certificate request |

---

## 8. Self-Signed Certificates

### Create ClusterIssuer

```yaml
# Save as: selfsigned-issuer.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-issuer
spec:
  selfSigned: {}
```

```bash
kubectl apply -f selfsigned-issuer.yaml
```

### Create Certificate

```yaml
# Save as: myapp-cert.yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: myapp-cert
  namespace: default
spec:
  secretName: myapp-tls-auto
  duration: 8760h  # 1 year
  renewBefore: 720h  # 30 days before expiry
  subject:
    organizations:
      - MyOrganization
  commonName: myapp.local
  dnsNames:
    - myapp.local
    - www.myapp.local
  issuerRef:
    name: selfsigned-issuer
    kind: ClusterIssuer
```

```bash
kubectl apply -f myapp-cert.yaml

# Check certificate status
kubectl get certificate
kubectl describe certificate myapp-cert

# Verify secret was created
kubectl get secret myapp-tls-auto
```

### Use in Ingress

```yaml
# Save as: ingress-auto-tls.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    cert-manager.io/cluster-issuer: "selfsigned-issuer"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.local
    secretName: myapp-tls-auto
  rules:
  - host: myapp.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

---

## 9. Let's Encrypt Certificates

**Note**: Let's Encrypt requires your domain to be publicly accessible.

### Create Let's Encrypt Issuer

```yaml
# Save as: letsencrypt-issuer.yaml

# Staging (for testing - doesn't count against rate limits)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    email: your-email@example.com
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-staging-key
    solvers:
    - http01:
        ingress:
          ingressClassName: nginx

---
# Production (use after testing with staging)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    email: your-email@example.com
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
    - http01:
        ingress:
          ingressClassName: nginx
```

```bash
kubectl apply -f letsencrypt-issuer.yaml
```

### Use Let's Encrypt in Ingress

```yaml
# Save as: production-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: production-ingress
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-prod-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

### Verify Certificate

```bash
# Check certificate status
kubectl get certificate

# Describe for details
kubectl describe certificate myapp-prod-tls

# Check certificate request
kubectl get certificaterequest

# View certificate secret
kubectl get secret myapp-prod-tls -o yaml
```

---

## 10. Troubleshooting

### Common Issues

#### Ingress Not Working

```bash
# Check ingress controller is running
kubectl get pods -n ingress-nginx

# Check ingress resource
kubectl describe ingress <ingress-name>

# Check ingress controller logs
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller

# Verify service exists and has endpoints
kubectl get svc <service-name>
kubectl get endpoints <service-name>
```

#### Certificate Not Issued

```bash
# Check certificate status
kubectl describe certificate <cert-name>

# Check certificate request
kubectl get certificaterequest
kubectl describe certificaterequest <request-name>

# Check cert-manager logs
kubectl logs -n cert-manager deployment/cert-manager

# Check challenges (for Let's Encrypt)
kubectl get challenges
kubectl describe challenge <challenge-name>
```

#### 404 Errors

```bash
# Verify path matching
kubectl describe ingress <ingress-name>

# Check if backend service is correct
kubectl get svc

# Test service directly
kubectl port-forward svc/<service-name> 8080:80
curl http://localhost:8080
```

#### SSL Certificate Errors

```bash
# Check if secret exists
kubectl get secret <tls-secret-name>

# Verify certificate content
kubectl get secret <tls-secret-name> -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -text -noout

# Check certificate expiry
kubectl get secret <tls-secret-name> -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -enddate -noout
```

### Useful Annotations

```yaml
metadata:
  annotations:
    # SSL redirect
    nginx.ingress.kubernetes.io/ssl-redirect: "true"

    # Rewrite target
    nginx.ingress.kubernetes.io/rewrite-target: /

    # CORS
    nginx.ingress.kubernetes.io/enable-cors: "true"
    nginx.ingress.kubernetes.io/cors-allow-origin: "*"

    # Proxy settings
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"

    # Rate limiting
    nginx.ingress.kubernetes.io/limit-rps: "10"

    # Basic auth
    nginx.ingress.kubernetes.io/auth-type: basic
    nginx.ingress.kubernetes.io/auth-secret: basic-auth
    nginx.ingress.kubernetes.io/auth-realm: "Authentication Required"
```

---

## Complete Example

Here's a complete example putting it all together:

```yaml
# Save as: complete-example.yaml

# Namespace
---
apiVersion: v1
kind: Namespace
metadata:
  name: webapp

# Deployment
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi

# Service
---
apiVersion: v1
kind: Service
metadata:
  name: webapp
  namespace: webapp
spec:
  selector:
    app: webapp
  ports:
  - port: 80
    targetPort: 80

# Certificate
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: webapp-cert
  namespace: webapp
spec:
  secretName: webapp-tls
  duration: 8760h
  renewBefore: 720h
  subject:
    organizations:
      - MyOrg
  commonName: webapp.local
  dnsNames:
    - webapp.local
  issuerRef:
    name: selfsigned-issuer
    kind: ClusterIssuer

# Ingress
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp-ingress
  namespace: webapp
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/enable-cors: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - webapp.local
    secretName: webapp-tls
  rules:
  - host: webapp.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: webapp
            port:
              number: 80
```

```bash
# Apply
kubectl apply -f complete-example.yaml

# Add to hosts
echo "$(minikube ip) webapp.local" | sudo tee -a /etc/hosts

# Test
curl -k https://webapp.local

# Clean up
kubectl delete namespace webapp
```

---

## Next Steps

You now understand Ingress and TLS! Continue to:

➡️ [05-practical-exercises.md](05-practical-exercises.md) - Hands-on exercises

---

## Quick Reference

```
┌────────────────────────────────────────────────────────────┐
│              INGRESS & TLS QUICK REFERENCE                  │
├────────────────────────────────────────────────────────────┤
│ INGRESS CONTROLLER                                          │
│   minikube addons enable ingress                           │
│   kubectl get pods -n ingress-nginx                        │
├────────────────────────────────────────────────────────────┤
│ INGRESS RESOURCES                                           │
│   kubectl get ingress                                       │
│   kubectl describe ingress <name>                          │
├────────────────────────────────────────────────────────────┤
│ CERT-MANAGER                                                │
│   kubectl get certificate                                   │
│   kubectl get clusterissuer                                │
│   kubectl get certificaterequest                           │
│   kubectl get challenges                                    │
├────────────────────────────────────────────────────────────┤
│ TLS SECRETS                                                 │
│   kubectl create secret tls <name> --key=key --cert=crt    │
│   kubectl get secret <name> -o yaml                        │
├────────────────────────────────────────────────────────────┤
│ DEBUGGING                                                   │
│   kubectl logs -n ingress-nginx deploy/ingress-nginx-ctrl  │
│   kubectl logs -n cert-manager deploy/cert-manager         │
└────────────────────────────────────────────────────────────┘
```
