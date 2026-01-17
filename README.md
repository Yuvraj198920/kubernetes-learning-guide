# Kubernetes Learning Guide for MacBook Pro M3

A comprehensive guide to learning Kubernetes and cloud-native infrastructure on your MacBook Pro M3 with Samsung T9 SSD.

## Prerequisites

- MacBook Pro M3 (Apple Silicon)
- Samsung T9 SSD (for storage)
- Basic terminal/command-line knowledge
- ~20GB free disk space (on SSD recommended)

## Guide Structure

| File | Topic | Estimated Time |
|------|-------|----------------|
| [01-mac-setup.md](01-mac-setup.md) | Initial Mac setup, Homebrew, Docker, Minikube | 30-45 min |
| [02-kubernetes-basics.md](02-kubernetes-basics.md) | Pods, Deployments, Services, ConfigMaps, Secrets | 1-2 hours |
| [03-helm-charts.md](03-helm-charts.md) | Helm package manager, charts, values | 1 hour |
| [04-ingress-tls.md](04-ingress-tls.md) | Ingress controllers, TLS/SSL, cert-manager | 1 hour |
| [05-practical-exercises.md](05-practical-exercises.md) | Hands-on exercises with real applications | 2-3 hours |
| [06-openeo-local.md](06-openeo-local.md) | Deploy OpenEO stack locally | 2-3 hours |

## Learning Path

```
Week 1: Foundation
├── Day 1-2: Mac Setup (01-mac-setup.md)
├── Day 3-5: Kubernetes Basics (02-kubernetes-basics.md)
└── Day 6-7: Practice & Review

Week 2: Advanced Topics
├── Day 1-2: Helm Charts (03-helm-charts.md)
├── Day 3-4: Ingress & TLS (04-ingress-tls.md)
└── Day 5-7: Practical Exercises (05-practical-exercises.md)

Week 3: Real-World Application
└── Deploy OpenEO Locally (06-openeo-local.md)
```

## Why Use External SSD?

Using your Samsung T9 SSD for Kubernetes provides:

1. **Preserve internal SSD lifespan** - Docker/K8s can be write-heavy
2. **More storage space** - Container images can consume 10-50GB easily
3. **Portability** - Take your entire lab setup anywhere
4. **Easy cleanup** - Reset everything by reformatting the SSD

## Quick Start

If you're impatient and want to get started immediately:

```bash
# Install Homebrew (if not installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install essentials
brew install docker minikube kubectl helm k9s

# Start Minikube
minikube start --driver=docker

# Verify
kubectl get nodes
```

Then follow the guides in order for deeper understanding.

## Tools You'll Learn

| Tool | Purpose |
|------|---------|
| Docker | Container runtime |
| Minikube | Local Kubernetes cluster |
| kubectl | Kubernetes CLI |
| Helm | Package manager for K8s |
| k9s | Terminal UI for K8s |
| cert-manager | TLS certificate automation |
| NGINX Ingress | HTTP routing and load balancing |

## Resources

- [Kubernetes Official Docs](https://kubernetes.io/docs/)
- [Minikube Handbook](https://minikube.sigs.k8s.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)
- [K9s GitHub](https://github.com/derailed/k9s)

## Support

If you get stuck:
1. Check the troubleshooting sections in each guide
2. Search the error message on Google/Stack Overflow
3. Check Kubernetes official documentation
4. Ask in Kubernetes Slack community

---

Let's begin with [01-mac-setup.md](01-mac-setup.md)!
