# 05 - Practical Exercises

Hands-on exercises to solidify your Kubernetes knowledge. Each exercise builds on previous concepts.

## Table of Contents

1. [Exercise 1: Deploy a Guestbook App](#exercise-1-deploy-a-guestbook-app)
2. [Exercise 2: WordPress with MySQL](#exercise-2-wordpress-with-mysql)
3. [Exercise 3: Microservices Application](#exercise-3-microservices-application)
4. [Exercise 4: CI/CD Pipeline Simulation](#exercise-4-cicd-pipeline-simulation)
5. [Exercise 5: Monitoring Stack](#exercise-5-monitoring-stack)
6. [Challenge Exercises](#challenge-exercises)

---

## Exercise 1: Deploy a Guestbook App

**Objective**: Deploy a multi-tier application with frontend and Redis backend.

### Architecture

```
┌─────────────────────────────────────────────────────────┐
│                       Ingress                            │
│                    guestbook.local                       │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   Frontend Service                       │
│                    (3 replicas)                          │
└─────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
┌─────────────────────┐       ┌─────────────────────┐
│   Redis Master      │       │   Redis Replica     │
│    (1 replica)      │       │    (2 replicas)     │
└─────────────────────┘       └─────────────────────┘
```

### Step 1: Create Namespace

```bash
kubectl create namespace guestbook
```

### Step 2: Deploy Redis Master

```yaml
# Save as: guestbook/redis-master.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-master
  namespace: guestbook
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
      role: master
  template:
    metadata:
      labels:
        app: redis
        role: master
    spec:
      containers:
      - name: redis
        image: redis:7
        ports:
        - containerPort: 6379
        resources:
          requests:
            cpu: 100m
            memory: 100Mi
---
apiVersion: v1
kind: Service
metadata:
  name: redis-master
  namespace: guestbook
spec:
  selector:
    app: redis
    role: master
  ports:
  - port: 6379
    targetPort: 6379
```

### Step 3: Deploy Redis Replicas

```yaml
# Save as: guestbook/redis-replica.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-replica
  namespace: guestbook
spec:
  replicas: 2
  selector:
    matchLabels:
      app: redis
      role: replica
  template:
    metadata:
      labels:
        app: redis
        role: replica
    spec:
      containers:
      - name: redis
        image: redis:7
        command:
          - redis-server
          - --replicaof
          - redis-master
          - "6379"
        ports:
        - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: redis-replica
  namespace: guestbook
spec:
  selector:
    app: redis
    role: replica
  ports:
  - port: 6379
    targetPort: 6379
```

### Step 4: Deploy Frontend

```yaml
# Save as: guestbook/frontend.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: guestbook
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guestbook
      tier: frontend
  template:
    metadata:
      labels:
        app: guestbook
        tier: frontend
    spec:
      containers:
      - name: php-redis
        image: gcr.io/google-samples/gb-frontend:v5
        env:
        - name: GET_HOSTS_FROM
          value: "dns"
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 100Mi
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: guestbook
spec:
  selector:
    app: guestbook
    tier: frontend
  ports:
  - port: 80
    targetPort: 80
```

### Step 5: Create Ingress

```yaml
# Save as: guestbook/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: guestbook-ingress
  namespace: guestbook
spec:
  ingressClassName: nginx
  rules:
  - host: guestbook.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
```

### Step 6: Deploy and Test

```bash
# Apply all files
kubectl apply -f guestbook/

# Add to /etc/hosts
echo "$(minikube ip) guestbook.local" | sudo tee -a /etc/hosts

# Open in browser
open http://guestbook.local

# Or use curl
curl http://guestbook.local
```

### Verification

```bash
# Check all resources
kubectl get all -n guestbook

# Check logs
kubectl logs -n guestbook -l app=guestbook

# Scale frontend
kubectl scale deployment frontend -n guestbook --replicas=5

# Clean up
kubectl delete namespace guestbook
```

---

## Exercise 2: WordPress with MySQL

**Objective**: Deploy WordPress with persistent storage and MySQL database.

### Step 1: Create Namespace and Secrets

```yaml
# Save as: wordpress/namespace-secrets.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: wordpress
---
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
  namespace: wordpress
type: Opaque
stringData:
  mysql-root-password: rootpassword123
  mysql-password: wppassword123
```

### Step 2: MySQL Deployment with PVC

```yaml
# Save as: wordpress/mysql.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
  namespace: wordpress
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
  namespace: wordpress
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-root-password
        - name: MYSQL_DATABASE
          value: wordpress
        - name: MYSQL_USER
          value: wordpress
        - name: MYSQL_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-password
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
      volumes:
      - name: mysql-storage
        persistentVolumeClaim:
          claimName: mysql-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: mysql
  namespace: wordpress
spec:
  selector:
    app: mysql
  ports:
  - port: 3306
    targetPort: 3306
  clusterIP: None  # Headless service
```

### Step 3: WordPress Deployment

```yaml
# Save as: wordpress/wordpress.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wordpress-pvc
  namespace: wordpress
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wordpress
  namespace: wordpress
spec:
  replicas: 1
  selector:
    matchLabels:
      app: wordpress
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: wordpress
    spec:
      containers:
      - name: wordpress
        image: wordpress:latest
        env:
        - name: WORDPRESS_DB_HOST
          value: mysql
        - name: WORDPRESS_DB_USER
          value: wordpress
        - name: WORDPRESS_DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-password
        - name: WORDPRESS_DB_NAME
          value: wordpress
        ports:
        - containerPort: 80
        volumeMounts:
        - name: wordpress-storage
          mountPath: /var/www/html
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
      volumes:
      - name: wordpress-storage
        persistentVolumeClaim:
          claimName: wordpress-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: wordpress
  namespace: wordpress
spec:
  selector:
    app: wordpress
  ports:
  - port: 80
    targetPort: 80
```

### Step 4: Ingress with TLS

```yaml
# Save as: wordpress/ingress.yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: wordpress-cert
  namespace: wordpress
spec:
  secretName: wordpress-tls
  duration: 8760h
  commonName: wordpress.local
  dnsNames:
    - wordpress.local
  issuerRef:
    name: selfsigned-issuer
    kind: ClusterIssuer
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: wordpress-ingress
  namespace: wordpress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - wordpress.local
    secretName: wordpress-tls
  rules:
  - host: wordpress.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: wordpress
            port:
              number: 80
```

### Step 5: Deploy and Test

```bash
# Apply all
kubectl apply -f wordpress/

# Wait for pods
kubectl get pods -n wordpress -w

# Add to hosts
echo "$(minikube ip) wordpress.local" | sudo tee -a /etc/hosts

# Open browser
open https://wordpress.local

# Check persistent storage
kubectl get pvc -n wordpress

# Clean up
kubectl delete namespace wordpress
```

---

## Exercise 3: Microservices Application

**Objective**: Deploy a microservices architecture with multiple services communicating with each other.

### Architecture

```
┌─────────────────────────────────────────────────────────┐
│                       Ingress                            │
│           /api/* → API Gateway                          │
│           /*     → Frontend                              │
└─────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
┌─────────────────────┐       ┌─────────────────────┐
│    API Gateway      │       │     Frontend        │
│   (routing/auth)    │       │    (static UI)      │
└─────────────────────┘       └─────────────────────┘
          │
    ┌─────┴─────┐
    ▼           ▼
┌────────┐ ┌────────┐
│ Users  │ │Products│
│Service │ │Service │
└────────┘ └────────┘
```

### Complete Manifest

```yaml
# Save as: microservices/all.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: microservices
---
# Users Service
apiVersion: apps/v1
kind: Deployment
metadata:
  name: users-service
  namespace: microservices
spec:
  replicas: 2
  selector:
    matchLabels:
      app: users
  template:
    metadata:
      labels:
        app: users
    spec:
      containers:
      - name: users
        image: hashicorp/http-echo
        args:
          - "-text={\"service\":\"users\",\"data\":[{\"id\":1,\"name\":\"John\"},{\"id\":2,\"name\":\"Jane\"}]}"
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: users-service
  namespace: microservices
spec:
  selector:
    app: users
  ports:
  - port: 80
    targetPort: 5678
---
# Products Service
apiVersion: apps/v1
kind: Deployment
metadata:
  name: products-service
  namespace: microservices
spec:
  replicas: 2
  selector:
    matchLabels:
      app: products
  template:
    metadata:
      labels:
        app: products
    spec:
      containers:
      - name: products
        image: hashicorp/http-echo
        args:
          - "-text={\"service\":\"products\",\"data\":[{\"id\":1,\"name\":\"Widget\"},{\"id\":2,\"name\":\"Gadget\"}]}"
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: products-service
  namespace: microservices
spec:
  selector:
    app: products
  ports:
  - port: 80
    targetPort: 5678
---
# API Gateway (NGINX with routing config)
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-gateway-config
  namespace: microservices
data:
  nginx.conf: |
    events { }
    http {
      server {
        listen 80;

        location /api/users {
          proxy_pass http://users-service/;
        }

        location /api/products {
          proxy_pass http://products-service/;
        }

        location /api/health {
          return 200 '{"status":"healthy"}';
          add_header Content-Type application/json;
        }
      }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: microservices
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        volumeMounts:
        - name: config
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf
      volumes:
      - name: config
        configMap:
          name: api-gateway-config
---
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
  namespace: microservices
spec:
  selector:
    app: api-gateway
  ports:
  - port: 80
    targetPort: 80
---
# Frontend
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: microservices
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: microservices
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
---
# Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: microservices-ingress
  namespace: microservices
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
  - host: app.local
    http:
      paths:
      - path: /api(/|$)(.*)
        pathType: ImplementationSpecific
        backend:
          service:
            name: api-gateway
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
```

### Deploy and Test

```bash
# Apply
kubectl apply -f microservices/

# Add hosts entry
echo "$(minikube ip) app.local" | sudo tee -a /etc/hosts

# Test endpoints
curl http://app.local/              # Frontend
curl http://app.local/api/health    # API Gateway health
curl http://app.local/api/users     # Users service
curl http://app.local/api/products  # Products service

# Check service discovery
kubectl exec -it -n microservices deploy/api-gateway -- \
  curl -s http://users-service

# Clean up
kubectl delete namespace microservices
```

---

## Exercise 4: CI/CD Pipeline Simulation

**Objective**: Simulate a deployment pipeline with staging and production environments.

### Step 1: Create Environments

```bash
# Create namespaces
kubectl create namespace staging
kubectl create namespace production
```

### Step 2: Deploy to Staging

```yaml
# Save as: cicd/staging.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: staging
  labels:
    environment: staging
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        version: "1.0.0"
    spec:
      containers:
      - name: app
        image: hashicorp/http-echo
        args: ["-text=Staging v1.0.0"]
        ports:
        - containerPort: 5678
        resources:
          requests:
            cpu: 50m
            memory: 64Mi
---
apiVersion: v1
kind: Service
metadata:
  name: myapp
  namespace: staging
spec:
  selector:
    app: myapp
  ports:
  - port: 80
    targetPort: 5678
```

### Step 3: Deploy to Production

```yaml
# Save as: cicd/production.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: production
  labels:
    environment: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        version: "1.0.0"
    spec:
      containers:
      - name: app
        image: hashicorp/http-echo
        args: ["-text=Production v1.0.0"]
        ports:
        - containerPort: 5678
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: myapp
  namespace: production
spec:
  selector:
    app: myapp
  ports:
  - port: 80
    targetPort: 5678
```

### Step 4: Simulate Deployment

```bash
# Deploy to staging
kubectl apply -f cicd/staging.yaml

# Test staging
kubectl port-forward -n staging svc/myapp 8081:80 &
curl http://localhost:8081

# If staging looks good, deploy to production
kubectl apply -f cicd/production.yaml

# Test production
kubectl port-forward -n production svc/myapp 8082:80 &
curl http://localhost:8082

# Simulate version update
kubectl set image deployment/myapp -n staging \
  app=hashicorp/http-echo --

# Watch rollout
kubectl rollout status deployment/myapp -n staging

# Promote to production
kubectl set image deployment/myapp -n production \
  app=hashicorp/http-echo --

# Rollback if needed
kubectl rollout undo deployment/myapp -n production
```

---

## Exercise 5: Monitoring Stack

**Objective**: Deploy Prometheus and Grafana for monitoring.

### Step 1: Deploy via Helm

```bash
# Add repos
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Create namespace
kubectl create namespace monitoring

# Install Prometheus
helm install prometheus prometheus-community/prometheus \
  --namespace monitoring \
  --set server.service.type=NodePort

# Install Grafana
helm install grafana grafana/grafana \
  --namespace monitoring \
  --set service.type=NodePort \
  --set adminPassword=admin123
```

### Step 2: Access Dashboards

```bash
# Get Grafana password (if not set)
kubectl get secret -n monitoring grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d; echo

# Access Grafana
minikube service grafana -n monitoring

# Access Prometheus
minikube service prometheus-server -n monitoring
```

### Step 3: Configure Grafana

1. Open Grafana in browser
2. Login (admin / admin123)
3. Add Prometheus data source:
   - URL: `http://prometheus-server:80`
4. Import dashboards:
   - Kubernetes cluster: ID `315`
   - Node Exporter: ID `1860`

### Step 4: Create Custom Dashboard

```bash
# Generate load for metrics
kubectl run loadgen --image=busybox --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://myapp.default.svc.cluster.local; done"
```

---

## Challenge Exercises

### Challenge 1: Blue-Green Deployment

Implement blue-green deployment:
- Deploy "blue" version
- Deploy "green" version alongside
- Switch traffic from blue to green
- Rollback if needed

<details>
<summary>Hint</summary>

Use two deployments with different labels (color: blue/green) and switch the service selector.

</details>

### Challenge 2: Canary Deployment

Implement canary deployment:
- Deploy stable version (90% traffic)
- Deploy canary version (10% traffic)
- Gradually increase canary traffic

<details>
<summary>Hint</summary>

Use NGINX Ingress annotations for traffic splitting:
```yaml
nginx.ingress.kubernetes.io/canary: "true"
nginx.ingress.kubernetes.io/canary-weight: "10"
```

</details>

### Challenge 3: Auto-scaling

Implement Horizontal Pod Autoscaler:
- Scale based on CPU usage
- Min 2 pods, max 10 pods
- Target 50% CPU utilization

<details>
<summary>Hint</summary>

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

</details>

### Challenge 4: Network Policies

Implement network isolation:
- Frontend can only talk to API
- API can only talk to database
- Database accepts only from API

<details>
<summary>Hint</summary>

Use NetworkPolicy resources with podSelector and ingress/egress rules.

</details>

---

## Next Steps

Continue to the final guide:

➡️ [06-openeo-local.md](06-openeo-local.md) - Deploy OpenEO locally

---

## Clean Up All Exercises

```bash
# Delete all exercise namespaces
kubectl delete namespace guestbook wordpress microservices staging production monitoring

# Stop any port forwards
pkill -f "kubectl port-forward"
```
