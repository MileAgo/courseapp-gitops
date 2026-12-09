# courseapp-gitops

GitOps repository for my [courseapp](https://github.com/MileAgo/courseapp) project. It holds the Helm chart and the per-environment configuration (dev, qa, prd), and Argo CD deploys it to Kubernetes using an ApplicationSet.

## Structure

```text
.
├── charts/
│   └── benny-app/              # Helm chart (templates + default values)
├── benny-app/
│   ├── dev/benny-app.yaml         # dev overrides
│   ├── qa/benny-app.yaml          # qa overrides
│   └── prd/benny-app.yaml         # prd overrides
└── applicationsets/
    └── benny-applicationset.yaml
```

## Environments

Each environment has its own `benny-app.yaml` on top of the chart defaults:

| | dev | qa | prd |
|---|---|---|---|
| replicas | 1 | 2 | 3 |
| CPU request / limit | 50m / 100m | 100m / 200m | 100m / 300m |
| memory request / limit | 64Mi / 128Mi | 64Mi / 128Mi | 128Mi / 256Mi |
| service type | ClusterIP | ClusterIP | LoadBalancer |
| namespace | `benny-dev` | `benny-qa` | `benny-prd` |

The image tag (`image.tag`) is also set per environment.

## ApplicationSet

`applicationsets/benny-applicationset.yaml` uses a Git directory generator on `benny-app/*`. It finds the three environment folders and creates one Argo CD Application for each (`benny-dev`, `benny-qa`, `benny-prd`). Every Application deploys the chart from `charts/benny-app` with that environment's `benny-app.yaml`, into its own namespace. Automated sync is on (`prune` and `selfHeal`), and namespaces are created automatically.

Adding a new environment only needs a new folder with a `benny-app.yaml` under `benny-app/`.

## How the pipeline updates it

After the Jenkins pipeline in the courseapp repo builds and pushes a new image, its `Update GitOps` stage:

1. clones this repo,
2. sets `image.repository` to `mileag0/<APP_NAME>` and `image.tag` to the build number in `benny-app/dev/<APP_NAME>.yaml` (default app: `benny-app`),
3. commits and pushes to `main`.

Argo CD sees the commit and rolls out the new version to **dev**. Promoting to qa or prd is done by changing `image.tag` in that environment's `benny-app.yaml` (a commit or PR), so every release is tracked in git and can be rolled back by reverting the commit.

## Setup

Jenkins needs a "Username with password" credential with the ID `github-creds` (GitHub username + personal access token with write access to this repo).

Install Argo CD and register the ApplicationSet:

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply -f applicationsets/benny-applicationset.yaml
```

Argo CD UI:

```bash
kubectl port-forward svc/argocd-server -n argocd 8081:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Then open https://localhost:8081 and log in as `admin`.

## Verify

```bash
kubectl get applications -n argocd
kubectl get pods -n benny-dev
kubectl get pods -n benny-qa
kubectl get pods -n benny-prd
kubectl port-forward -n benny-dev svc/benny-dev-benny-app 8080:80
```

The service name is `<application name>-benny-app`, so for dev it is `benny-dev-benny-app`. The app is then at http://localhost:8080.

Render an environment locally without a cluster:

```bash
helm template benny-dev charts/benny-app -f benny-app/dev/benny-app.yaml
```
