# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a GitLab Helm chart deployment repository containing configuration for a complete GitLab instance on Kubernetes. The repository uses the official GitLab Helm chart with extensive customizations.

## Architecture

### Core Components
- **GitLab CE**: Community Edition v18.3.2 configured with domain `gitlab.joonlog.store`
- **PostgreSQL**: Bitnami PostgreSQL with custom initialization scripts and registry database integration
- **Redis**: Standalone Redis with authentication enabled
- **NGINX Ingress**: Primary ingress controller with SSL/TLS termination and security headers
- **Container Registry**: Enabled with GitLab integration
- **GitLab Runner**: Kubernetes-based CI/CD runners with S3 cache integration
- **Prometheus**: Monitoring stack with custom scraping configurations
- **Certificate Manager**: Let's Encrypt integration for automatic SSL certificates

### Key Configuration Areas

**Storage & Persistence:**
- Object storage configured for LFS, artifacts, uploads, packages
- MinIO integration for S3-compatible storage
- Registry database with dedicated password management

**Security & Authentication:**
- NGINX security headers and SSL cipher configuration
- Shared secrets management with automatic generation
- RBAC enabled for all components
- Pod security contexts with non-root users

**Networking:**
- NGINX Ingress with MetalLB integration
- Dual-stack IP family support
- SSH access through GitLab Shell (port 22)
- Internal service mesh communication

## Common Commands

### Helm Deployment
```bash
# Deploy GitLab with custom values
helm repo add gitlab https://charts.gitlab.io/
helm repo update
helm install gitlab gitlab/gitlab -f values.yaml

# Upgrade existing deployment
helm upgrade gitlab gitlab/gitlab -f values.yaml

# Check deployment status
helm status gitlab
kubectl get pods -A
```

### Validation & Testing
```bash
# Validate YAML syntax
yamllint values.yaml

# Dry-run deployment
helm install gitlab gitlab/gitlab -f values.yaml --dry-run --debug

# Test ingress connectivity
kubectl get ingress
curl -I https://gitlab.joonlog.store
```

### Troubleshooting
```bash
# Check GitLab pods status
kubectl get pods -l app=gitlab

# View logs for specific components
kubectl logs -l app=webservice
kubectl logs -l app=sidekiq
kubectl logs -l app=gitaly

# Check secrets generation
kubectl get secrets | grep gitlab
```

## Development Notes

- Configuration follows GitLab's production-ready defaults with security hardening
- All components use non-root containers with security contexts
- Prometheus monitoring is integrated with custom service discovery
- The deployment supports both HTTP and HTTPS with automatic redirects
- Runner cache is configured to use MinIO S3-compatible storage
- Database initialization includes custom scripts for registry integration

## Security Configuration

- NGINX configured with modern TLS (TLSv1.2, TLSv1.3) and secure ciphers
- HSTS enabled with 2-year max-age
- Security headers including Referrer-Policy
- Pod Security Standards with RuntimeDefault seccomp profiles
- Shared secrets automatically rotated and managed
- RBAC with least-privilege principles

## Monitoring & Observability

- Prometheus scraping configured for GitLab services
- Custom metrics collection for Kubernetes API and pod endpoints
- Service annotations for automatic discovery
- Retention set to 15 days for metrics storage