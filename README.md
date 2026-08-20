```markdown
# Kubernetes Mini Project – Two-Service App on Kind

This project demonstrates how to deploy a simple two-service application (Node.js backend + Nginx frontend) on a local Kubernetes cluster using **Kind** and **kubectl**.

It covers core Kubernetes concepts:
- Pods, Deployments, Services, Ingress
- ConfigMaps and Secrets
- Reverse proxy with NGINX Ingress Controller
- Environment-based configuration

## Architecture

- **Frontend**: Nginx serving a static HTML page that fetches data from the backend.
- **Backend**: Node.js/Express API exposing `/api/message`.
- **Ingress Controller**: NGINX Ingress routes `/api` to backend and `/` to frontend.
- **ConfigMap**: Stores the backend message environment variable.
- **Secret**: Stores a dummy API key as a base64-encoded value.

## Files

- `backend-deployment.yml` – Deployment for backend pod
- `backend-service.yml` – Service to expose backend internally
- `frontend-deployment.yml` – Deployment for frontend pod
- `frontend-service.yml` – Service to expose frontend internally
- `app-ingress.yaml` – Ingress rules for routing external traffic
- `backend-configmap.yaml` – ConfigMap for non-sensitive config
- `backend-secret.yaml` – Secret for sensitive data
- `kind-config.yaml` – Kind cluster config with port mappings

## Prerequisites

- Docker Desktop (running)
- Kind installed
- kubectl installed
- Basic familiarity with terminal commands

## How to Run

1. Create the Kubernetes cluster with port mappings:

   ```bash
   kind create cluster --name platform-dev --config kind-config.yaml
   ```

2. Install the NGINX Ingress Controller:

   ```bash
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
   ```

   Wait for it to be ready:

   ```bash
   kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=90s
   ```

3. Create the namespace and deploy all resources:

   ```bash
   kubectl create namespace platform
   kubectl apply -f backend-deployment.yml
   kubectl apply -f backend-service.yml
   kubectl apply -f frontend-deployment.yml
   kubectl apply -f frontend-service.yml
   kubectl apply -f backend-configmap.yaml
   kubectl apply -f backend-secret.yaml
   kubectl apply -f app-ingress.yaml
   ```

4. Access the application:

   Open `http://localhost` in your browser (if port 80 is mapped by Kind).  
   If port 80 is not mapped, use:

   ```bash
   kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
   ```

   Then open `http://localhost:8080`.

## What This Demonstrates

- Writing Kubernetes manifests from scratch
- Using ConfigMaps and Secrets correctly
- Setting up Ingress routing
- Debugging common networking issues
- Applying infrastructure as code through YAML

## Next Steps

- Package the manifests into a Helm chart
- Add GitOps with ArgoCD
- Integrate CI/CD to automatically deploy updates
- Move to a cloud-managed Kubernetes cluster (EKS)
```