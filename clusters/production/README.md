# Flux CD + GHCR Image Automation (FluxBot)

This directory configures Flux CD GitOps reconciliation and automated container image updates (`FluxBot`) for the Krypt microservices.

## How It Works

1. **CI pushes images to GHCR**: On every push to `main` (excluding `k8s/**`, `clusters/**`, and `**.md`), `.github/workflows/docker-build-push.yaml` builds and pushes all four services to `ghcr.io/animesha867/<service>` with tags `main-<short-sha>-<unix-ts>` and `latest`.
2. **Flux scans GHCR**: `ImageRepository` resources in `image-automation/image-repositories.yaml` poll GHCR every minute.
3. **Flux selects newest build**: `ImagePolicy` resources in `image-automation/image-policies.yaml` filter tags matching `^main-[a-f0-9]+-(?P<ts>[0-9]+)$` and pick the highest Unix timestamp.
4. **FluxBot commits updates**: `ImageUpdateAutomation` rewrites the `# {"$imagepolicy": ...}` lines in `k8s/production/*-deployment.yaml` and pushes a commit authored by `FluxBot` back to `main`.
5. **Flux reconciles the cluster**: `Kustomization/krypt-app` applies `./k8s` to the cluster automatically.

## One-Time Setup

### 1. Make GHCR Packages Public (after first workflow run)

The first time GitHub Actions pushes to `ghcr.io/animesha867/*`, GitHub creates the packages as **private** by default. Since the cluster pulls without `imagePullSecrets`, set each package's visibility to **Public** under:
`GitHub Profile -> Packages -> <service-name> -> Package settings -> Change visibility -> Public`

Packages:
- `auth-service`
- `diary-service`
- `frontend-service`
- `streak-service`

### 2. Bootstrap Flux on Your Kubernetes Cluster

Export a GitHub Personal Access Token (`repo` scope) and run:

```bash
export GITHUB_TOKEN=<your-github-pat>

flux bootstrap github \
  --owner=AnimeshA867 \
  --repository=daily_diary-micro-serviced \
  --branch=main \
  --path=clusters/production \
  --personal \
  --read-write-key \
  --components-extra=image-reflector-controller,image-automation-controller
```

> `--read-write-key` is required so `FluxBot` has permission to push image-update commits back to `main`.

### 3. Verify Reconciliation

```bash
flux check
flux get kustomizations -A
flux get images all -A
kubectl get pods -n krypt
```
