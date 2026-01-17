# 03 - Helm Charts

Helm is the package manager for Kubernetes. This guide covers creating, using, and managing Helm charts.

## Table of Contents

1. [What is Helm?](#1-what-is-helm)
2. [Helm Basics](#2-helm-basics)
3. [Using Public Charts](#3-using-public-charts)
4. [Creating Your Own Chart](#4-creating-your-own-chart)
5. [Chart Templates](#5-chart-templates)
6. [Values and Configuration](#6-values-and-configuration)
7. [Chart Dependencies](#7-chart-dependencies)
8. [Chart Hooks](#8-chart-hooks)
9. [Best Practices](#9-best-practices)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. What is Helm?

### The Problem Helm Solves

Without Helm:
```bash
# Deploy an app with multiple resources
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f ingress.yaml
# Managing versions, upgrades, rollbacks is manual
```

With Helm:
```bash
# One command to deploy everything
helm install my-app ./my-chart

# Easy upgrades and rollbacks
helm upgrade my-app ./my-chart
helm rollback my-app 1
```

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Chart** | Package containing K8s resource definitions |
| **Release** | Instance of a chart running in cluster |
| **Repository** | Collection of charts |
| **Values** | Configuration for a chart |

---

## 2. Helm Basics

### Verify Installation

```bash
# Check Helm version
helm version

# Should show:
# version.BuildInfo{Version:"v3.x.x", ...}
```

### Basic Commands

```bash
# Search for charts
helm search hub nginx           # Search Artifact Hub
helm search repo nginx          # Search added repos

# Add repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Install a chart
helm install my-release bitnami/nginx

# List releases
helm list
helm list -A                    # All namespaces

# Get release info
helm status my-release
helm get values my-release
helm get manifest my-release    # See generated YAML

# Upgrade release
helm upgrade my-release bitnami/nginx --set replicaCount=3

# Rollback
helm rollback my-release 1      # Rollback to revision 1

# Uninstall
helm uninstall my-release
```

---

## 3. Using Public Charts

### Popular Repositories

```bash
# Add common repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add jetstack https://charts.jetstack.io

# Update all repos
helm repo update

# List repos
helm repo list
```

### Install with Custom Values

```bash
# See available values
helm show values bitnami/nginx

# Install with inline values
helm install my-nginx bitnami/nginx \
  --set replicaCount=2 \
  --set service.type=NodePort

# Install with values file
cat > my-values.yaml <<EOF
replicaCount: 3
service:
  type: NodePort
  nodePort: 30080
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
EOF

helm install my-nginx bitnami/nginx -f my-values.yaml

# Install in specific namespace
helm install my-nginx bitnami/nginx -n web --create-namespace
```

### Inspect Charts Before Installing

```bash
# Show chart info
helm show chart bitnami/nginx

# Show default values
helm show values bitnami/nginx

# Show all info
helm show all bitnami/nginx

# Dry run (see what would be created)
helm install my-nginx bitnami/nginx --dry-run

# Generate YAML without installing
helm template my-nginx bitnami/nginx > nginx-manifests.yaml
```

---

## 4. Creating Your Own Chart

### Create Chart Skeleton

```bash
# Create new chart
helm create my-webapp

# This creates:
my-webapp/
├── Chart.yaml          # Chart metadata
├── values.yaml         # Default values
├── charts/             # Dependencies
├── templates/          # Template files
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── serviceaccount.yaml
│   ├── _helpers.tpl    # Template helpers
│   ├── NOTES.txt       # Post-install notes
│   └── tests/
│       └── test-connection.yaml
└── .helmignore         # Files to ignore
```

### Chart.yaml

```yaml
# my-webapp/Chart.yaml
apiVersion: v2
name: my-webapp
description: A simple web application
type: application
version: 0.1.0           # Chart version
appVersion: "1.0.0"      # App version

# Optional metadata
keywords:
  - web
  - nginx
home: https://example.com
sources:
  - https://github.com/example/my-webapp
maintainers:
  - name: Your Name
    email: you@example.com
```

### Simple Example Chart

Let's create a minimal chart from scratch:

```bash
mkdir -p simple-app/templates
```

```yaml
# simple-app/Chart.yaml
apiVersion: v2
name: simple-app
description: A minimal Helm chart
version: 0.1.0
appVersion: "1.0"
```

```yaml
# simple-app/values.yaml
replicaCount: 1

image:
  repository: nginx
  tag: "latest"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

resources:
  requests:
    memory: "64Mi"
    cpu: "100m"
  limits:
    memory: "128Mi"
    cpu: "200m"
```

```yaml
# simple-app/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-deployment
  labels:
    app: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        ports:
        - containerPort: 80
        resources:
          {{- toYaml .Values.resources | nindent 10 }}
```

```yaml
# simple-app/templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-service
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Release.Name }}
  ports:
  - port: {{ .Values.service.port }}
    targetPort: 80
```

```
# simple-app/templates/NOTES.txt
Thank you for installing {{ .Chart.Name }}!

Your release is named: {{ .Release.Name }}

To access the application:
{{- if eq .Values.service.type "NodePort" }}
  export NODE_PORT=$(kubectl get svc {{ .Release.Name }}-service -o jsonpath='{.spec.ports[0].nodePort}')
  echo "Access at: http://$(minikube ip):$NODE_PORT"
{{- else }}
  kubectl port-forward svc/{{ .Release.Name }}-service 8080:{{ .Values.service.port }}
  echo "Access at: http://localhost:8080"
{{- end }}
```

### Install Your Chart

```bash
# Lint chart (check for errors)
helm lint simple-app/

# Dry run
helm install test simple-app/ --dry-run

# Install
helm install my-app simple-app/

# Install with custom values
helm install my-app simple-app/ \
  --set replicaCount=3 \
  --set service.type=NodePort
```

---

## 5. Chart Templates

### Template Syntax

Helm uses Go templates. Here are the essentials:

#### Variables and Objects

```yaml
# Built-in objects
{{ .Release.Name }}        # Release name
{{ .Release.Namespace }}   # Namespace
{{ .Chart.Name }}          # Chart name
{{ .Chart.Version }}       # Chart version
{{ .Values.key }}          # Value from values.yaml

# Nested values
{{ .Values.image.repository }}
```

#### Control Structures

```yaml
# If/else
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
# ...
{{- end }}

# If/else/else if
{{- if eq .Values.service.type "NodePort" }}
  nodePort: {{ .Values.service.nodePort }}
{{- else if eq .Values.service.type "LoadBalancer" }}
  # LoadBalancer config
{{- end }}

# Range (loops)
{{- range .Values.ingress.hosts }}
  - host: {{ .host }}
    http:
      paths:
      {{- range .paths }}
        - path: {{ . }}
      {{- end }}
{{- end }}
```

#### Whitespace Control

```yaml
# {{- removes whitespace before
# -}} removes whitespace after

# Without control:
metadata:
  labels:
    {{ .Values.labels }}

# With control:
metadata:
  labels:
    {{- .Values.labels | nindent 4 }}
```

#### Functions and Pipelines

```yaml
# Quote values
env:
- name: PASSWORD
  value: {{ .Values.password | quote }}

# Default values
image: {{ .Values.image | default "nginx:latest" }}

# Multiple functions (pipeline)
{{ .Values.name | upper | quote }}

# Indent
spec:
  {{- toYaml .Values.resources | nindent 2 }}

# Required values (fail if missing)
{{ required "A valid database host is required!" .Values.database.host }}
```

### Helper Templates (_helpers.tpl)

```yaml
# templates/_helpers.tpl

{{/*
Create a fully qualified app name
*/}}
{{- define "myapp.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "myapp.labels" -}}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version }}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "myapp.selectorLabels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

Using helpers:

```yaml
# templates/deployment.yaml
metadata:
  name: {{ include "myapp.fullname" . }}
  labels:
    {{- include "myapp.labels" . | nindent 4 }}
spec:
  selector:
    matchLabels:
      {{- include "myapp.selectorLabels" . | nindent 6 }}
```

---

## 6. Values and Configuration

### values.yaml Structure

```yaml
# values.yaml

# Application settings
replicaCount: 1

image:
  repository: myapp
  tag: "1.0.0"
  pullPolicy: IfNotPresent

# Service configuration
service:
  type: ClusterIP
  port: 80
  annotations: {}

# Ingress configuration
ingress:
  enabled: false
  className: nginx
  annotations: {}
  hosts:
    - host: myapp.local
      paths:
        - path: /
          pathType: Prefix
  tls: []

# Resource limits
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 200m
    memory: 256Mi

# Autoscaling
autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80

# ConfigMap data
config:
  DATABASE_HOST: localhost
  LOG_LEVEL: info

# Secrets (usually override in production)
secrets:
  databasePassword: ""
```

### Override Values

```bash
# Single value
helm install my-app ./chart --set replicaCount=3

# Nested value
helm install my-app ./chart --set image.tag=2.0.0

# Multiple values
helm install my-app ./chart \
  --set replicaCount=3 \
  --set image.tag=2.0.0 \
  --set service.type=NodePort

# Array values
helm install my-app ./chart --set ingress.hosts[0].host=example.com

# From file
helm install my-app ./chart -f production-values.yaml

# Multiple files (later files override earlier)
helm install my-app ./chart \
  -f values.yaml \
  -f production-values.yaml \
  -f secrets.yaml
```

### Environment-Specific Values

```yaml
# values-dev.yaml
replicaCount: 1
image:
  tag: "dev"
resources:
  requests:
    cpu: 100m
    memory: 128Mi

# values-prod.yaml
replicaCount: 5
image:
  tag: "1.0.0"
resources:
  requests:
    cpu: 500m
    memory: 512Mi
autoscaling:
  enabled: true
```

```bash
# Deploy to dev
helm install my-app ./chart -f values-dev.yaml

# Deploy to prod
helm install my-app ./chart -f values-prod.yaml
```

---

## 7. Chart Dependencies

### Define Dependencies

```yaml
# Chart.yaml
apiVersion: v2
name: my-app
version: 1.0.0

dependencies:
  - name: postgresql
    version: "12.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled

  - name: redis
    version: "17.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: redis.enabled
```

### Manage Dependencies

```bash
# Download dependencies
helm dependency update ./my-app

# This creates:
# my-app/charts/postgresql-12.x.x.tgz
# my-app/charts/redis-17.x.x.tgz
# my-app/Chart.lock

# List dependencies
helm dependency list ./my-app
```

### Configure Dependencies

```yaml
# values.yaml

# Enable/disable dependencies
postgresql:
  enabled: true
  auth:
    username: myuser
    password: mypassword
    database: mydb

redis:
  enabled: false
```

---

## 8. Chart Hooks

Hooks allow running actions at specific points in the release lifecycle.

### Hook Types

| Hook | When it runs |
|------|--------------|
| `pre-install` | Before resources are installed |
| `post-install` | After resources are installed |
| `pre-upgrade` | Before resources are upgraded |
| `post-upgrade` | After resources are upgraded |
| `pre-delete` | Before resources are deleted |
| `post-delete` | After resources are deleted |
| `pre-rollback` | Before rollback |
| `post-rollback` | After rollback |

### Hook Example

```yaml
# templates/post-install-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ .Release.Name }}-db-migrate
  annotations:
    "helm.sh/hook": post-install,post-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: migrate
        image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
        command: ["./migrate.sh"]
```

---

## 9. Best Practices

### Chart Structure

```
my-chart/
├── Chart.yaml              # Required
├── values.yaml             # Required
├── values.schema.json      # Optional: JSON schema for values
├── README.md               # Documentation
├── LICENSE                 # License file
├── charts/                 # Dependencies
├── crds/                   # Custom Resource Definitions
└── templates/
    ├── NOTES.txt           # Post-install notes
    ├── _helpers.tpl        # Template helpers
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    ├── secret.yaml
    ├── ingress.yaml
    └── tests/
        └── test-connection.yaml
```

### Naming Conventions

```yaml
# Use release name as prefix
metadata:
  name: {{ .Release.Name }}-myresource

# Use standard labels
metadata:
  labels:
    app.kubernetes.io/name: {{ .Chart.Name }}
    app.kubernetes.io/instance: {{ .Release.Name }}
    app.kubernetes.io/version: {{ .Chart.AppVersion }}
    app.kubernetes.io/managed-by: {{ .Release.Service }}
```

### Values Schema

```json
// values.schema.json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["image"],
  "properties": {
    "replicaCount": {
      "type": "integer",
      "minimum": 1
    },
    "image": {
      "type": "object",
      "required": ["repository"],
      "properties": {
        "repository": {
          "type": "string"
        },
        "tag": {
          "type": "string"
        }
      }
    }
  }
}
```

### Testing

```yaml
# templates/tests/test-connection.yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ .Release.Name }}-test"
  annotations:
    "helm.sh/hook": test
spec:
  restartPolicy: Never
  containers:
  - name: curl
    image: curlimages/curl
    command: ['curl']
    args: ['{{ .Release.Name }}-service:{{ .Values.service.port }}']
```

```bash
# Run tests
helm test my-release
```

---

## 10. Troubleshooting

### Common Issues

#### Template Rendering Errors

```bash
# Debug template rendering
helm template my-release ./chart --debug

# Dry run with debug
helm install my-release ./chart --dry-run --debug
```

#### Value Not Found

```yaml
# Use default to prevent nil errors
{{ .Values.optional.value | default "defaultValue" }}

# Or check if defined
{{- if .Values.optional }}
  value: {{ .Values.optional.value }}
{{- end }}
```

#### Indentation Issues

```yaml
# Wrong - will produce invalid YAML
spec:
  containers:
  {{ toYaml .Values.containers }}

# Correct - use nindent
spec:
  containers:
    {{- toYaml .Values.containers | nindent 4 }}
```

### Useful Debug Commands

```bash
# See what Helm generated
helm get manifest my-release

# See computed values
helm get values my-release
helm get values my-release --all   # Including defaults

# See release history
helm history my-release

# Debug hooks
helm get hooks my-release
```

---

## Practice Exercise

Create a complete chart for a web application:

```bash
# 1. Create chart
helm create webapp-chart
cd webapp-chart

# 2. Modify values.yaml with your configuration

# 3. Lint
helm lint .

# 4. Dry run
helm install test . --dry-run

# 5. Install
helm install my-webapp . -n dev --create-namespace

# 6. Test
helm test my-webapp -n dev

# 7. Upgrade with new values
helm upgrade my-webapp . --set replicaCount=3 -n dev

# 8. Rollback
helm rollback my-webapp 1 -n dev

# 9. Clean up
helm uninstall my-webapp -n dev
```

---

## Next Steps

You now understand Helm! Continue to:

➡️ [04-ingress-tls.md](04-ingress-tls.md) - Set up Ingress and TLS certificates

---

## Quick Reference

```
┌────────────────────────────────────────────────────────────┐
│                    HELM QUICK REFERENCE                     │
├────────────────────────────────────────────────────────────┤
│ REPOS                                                       │
│   helm repo add <name> <url>                               │
│   helm repo update                                          │
│   helm search repo <keyword>                               │
├────────────────────────────────────────────────────────────┤
│ RELEASES                                                    │
│   helm install <release> <chart> [-f values.yaml]          │
│   helm upgrade <release> <chart>                           │
│   helm rollback <release> <revision>                       │
│   helm uninstall <release>                                 │
│   helm list [-A]                                           │
├────────────────────────────────────────────────────────────┤
│ DEVELOPMENT                                                 │
│   helm create <name>                                        │
│   helm lint <chart>                                         │
│   helm template <release> <chart>                          │
│   helm install <release> <chart> --dry-run --debug         │
├────────────────────────────────────────────────────────────┤
│ DEBUG                                                       │
│   helm get manifest <release>                              │
│   helm get values <release> [--all]                        │
│   helm history <release>                                    │
└────────────────────────────────────────────────────────────┘
```
