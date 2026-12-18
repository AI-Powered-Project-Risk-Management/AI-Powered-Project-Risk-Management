# APPRM Kubernetes Deployment

These manifests deploy the **five backend services present in this repository**:
`access-service`, `project-service`, `dependency-service`, `risk-ai`, and `reports-service`.

They reflect the current Docker setup:
- Each image runs Uvicorn on container port `8000`.
- Each service currently exposes `GET /` as its basic running/status endpoint.
- Kubernetes Services are internal `ClusterIP` services.
- One replica is configured per service.
- No database, frontend, Ingress, Prometheus, or Grafana resources are invented here because those deployment artifacts are not present in the current repository snapshot.

## 1. Prerequisites

- A working Kubernetes cluster (`minikube`, Docker Desktop Kubernetes, or a university cluster).
- `kubectl` configured for that cluster.
- The five images successfully built and published to GHCR by the repository GitHub Actions workflow.

The image names used are:
- `ghcr.io/abdelrahmanhamed123/access-service:latest`
- `ghcr.io/abdelrahmanhamed123/project-service:latest`
- `ghcr.io/abdelrahmanhamed123/dependency-service:latest`
- `ghcr.io/abdelrahmanhamed123/risk-ai:latest`
- `ghcr.io/abdelrahmanhamed123/reports-service:latest`

**Important:** A successful GitHub Actions run that publishes all five packages is a prerequisite. The existence of these manifests does not prove that the images have already been published.

## 2. Configure GHCR image access

The pod template references an image pull secret named `ghcr-pull-secret`.
If the GHCR packages are public, you can remove the `imagePullSecrets` block from each Deployment. If they are private, create a GitHub Personal Access Token (classic) with `read:packages` access and use:

```bash
kubectl create namespace apprm

# In PowerShell, set these without putting the token directly in shell history:
$env:GHCR_USER = "YOUR_GITHUB_USERNAME"
$env:GHCR_TOKEN = "YOUR_TOKEN_WITH_read:packages"

kubectl create secret docker-registry ghcr-pull-secret `
  --namespace apprm `
  --docker-server=ghcr.io `
  --docker-username=$env:GHCR_USER `
  --docker-password=$env:GHCR_TOKEN

Remove-Item Env:GHCR_TOKEN
```

Do not commit the token or secret values to Git.

If the namespace already exists, the `kubectl create namespace apprm` command may report `AlreadyExists`; that is safe to ignore.

## 3. Deploy

From the repository root:

```bash
kubectl apply -k k8s/
kubectl get deployments -n apprm
kubectl get pods -n apprm
kubectl get services -n apprm
```

Wait for all five deployments:

```bash
kubectl rollout status deployment/access-service -n apprm
kubectl rollout status deployment/project-service -n apprm
kubectl rollout status deployment/dependency-service -n apprm
kubectl rollout status deployment/risk-ai -n apprm
kubectl rollout status deployment/reports-service -n apprm
```

## 4. Test a service

All services currently expose only the root status endpoint in `main.py`. For example:

```bash
kubectl port-forward -n apprm service/access-service 8001:8000
```

In another terminal:

```bash
curl http://127.0.0.1:8001/
```

Expected response:

```json
{"service":"running successfully"}
```

Repeat with another service name to test the others.

## 5. Troubleshooting

```bash
kubectl describe pod POD_NAME -n apprm
kubectl logs deployment/access-service -n apprm
kubectl get events -n apprm --sort-by=.metadata.creationTimestamp
```

- `ImagePullBackOff`: check that the GHCR package exists, the image name/tag is correct, and `ghcr-pull-secret` has `read:packages` permission.
- `CrashLoopBackOff`: inspect container logs and confirm the image starts Uvicorn on port `8000`.
- Failed probes: confirm `GET /` returns HTTP 200 in the image currently deployed.

## 6. Diagram consistency notes

The deployment diagram should show:
- One Kubernetes Namespace: `apprm`.
- Five Deployments, each with one Pod replica.
- Five internal ClusterIP Services.
- Each Pod listens on TCP `8000`.
- GHCR as the container image registry.
- `kubectl port-forward` for demonstration access; no Ingress or public LoadBalancer is configured.

This is a deployable baseline for the repository's current service skeletons. It is not evidence that the full business workflows, databases, or frontend are production-deployed.
