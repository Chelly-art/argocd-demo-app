# Local ArgoCD GitOps Demo

A local kind cluster running ArgoCD, deploying an Nginx app from this repo with automated sync.

- **Setup guide:** [local-argocd-setup.md](local-argocd-setup.md) (exact commands and troubleshooting notes)
- **Demo evidence:** [demo/](demo/README.md) (a Git commit changing replicas, scaled by ArgoCD)
- **App manifests:** [apps/nginx/](apps/nginx/) (Deployment and Service)
- **ArgoCD Application:** [argocd/application.yaml](argocd/application.yaml) (automated sync, prune, self-heal)

## What it shows
1. Local kind cluster, ArgoCD UI at https://localhost:8080
2. Nginx app synced automatically from this repo
3. Changing `replicas` in Git and pushing makes ArgoCD scale the pods with no manual `kubectl scale`
4. Self-heal: manual changes in the cluster are reverted to match Git
