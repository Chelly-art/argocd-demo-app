# Local ArgoCD Setup (kind + GitOps demo)

Run ArgoCD on a local Kubernetes cluster and deploy a sample Nginx app via GitOps. Changing `replicas` in Git should automatically scale the pods.

**Time:** ~20 minutes. **Flow:** kind + kubectl + ArgoCD stable manifest.

---

## 0. Prerequisites

- Docker running (`docker info` should succeed)
- Git and a GitHub (or GitLab) account
- ~4 GB free RAM for Docker

## 1. Install tools

**macOS (Homebrew)**

```bash
brew install kind kubectl argocd
```

**Linux (amd64)**

```bash
# kind (check https://kind.sigs.k8s.io for the latest version)
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# argocd CLI (optional, but handy)
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd && sudo mv argocd /usr/local/bin/
```

Verify:

```bash
kind version && kubectl version --client && docker --version
```

## 2. Create the cluster

```bash
kind create cluster --name argocd-demo
kubectl cluster-info --context kind-argocd-demo
kubectl get nodes
```

Expected: node `argocd-demo-control-plane` with status `Ready`.

> Minikube alternative: `minikube start --driver=docker`, then continue from step 3.

## 3. Install ArgoCD

```bash
kubectl create namespace argocd

kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait until everything is ready:

```bash
kubectl wait --for=condition=available deployment --all -n argocd --timeout=300s
kubectl get pods -n argocd
```

## 4. Access the UI

In a dedicated terminal (leave it running):

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Open **https://localhost:8080** (accept the self-signed certificate warning). Log in with username `admin` and the password above.

> After first login, change the password and delete the initial secret:
> `kubectl -n argocd delete secret argocd-initial-admin-secret`

## 5. Create the Git repo

Create a new **public** repo on GitHub, e.g. `argocd-demo-app`, and clone it:

```bash
export GH_USER=<YOUR_GITHUB_USERNAME>
git clone https://github.com/$GH_USER/argocd-demo-app.git
cd argocd-demo-app
mkdir -p apps/nginx argocd
```

Layout:

```
argocd-demo-app/
├── apps/nginx/
│   ├── deployment.yaml
│   └── service.yaml
└── argocd/
    └──cd ~/argocd-demo-app
cat > local-argocd-setup.md <<'GUIDE_EOF'
# Local ArgoCD Setup (kind + GitOps demo)

Run ArgoCD on a local Kubernetes cluster and deploy a sample Nginx app via GitOps. Changing `replicas` in Git should automatically scale the pods.

**Time:** ~20 minutes. **Flow:** kind + kubectl + ArgoCD stable manifest.

---

## 0. Prerequisites

- Docker running (`docker info` should succeed)
- Git and a GitHub (or GitLab) account
- ~4 GB free RAM for Docker

## 1. Install tools

**macOS (Homebrew)**

```bash
brew install kind kubectl argocd
```

**Linux (amd64)**

```bash
# kind (check https://kind.sigs.k8s.io for the latest version)
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# argocd CLI (optional, but handy)
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd && sudo mv argocd /usr/local/bin/
```

Verify:

```bash
kind version && kubectl version --client && docker --version
```

## 2. Create the cluster

```bash
kind create cluster --name argocd-demo
kubectl cluster-info --context kind-argocd-demo
kubectl get nodes
```

Expected: node `argocd-demo-control-plane` with status `Ready`.

> Minikube alternative: `minikube start --driver=docker`, then continue from step 3.

## 3. Install ArgoCD

```bash
kubectl create namespace argocd

kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait until everything is ready:

```bash
kubectl wait --for=condition=available deployment --all -n argocd --timeout=300s
kubectl get pods -n argocd
```

## 4. Access the UI

In a dedicated terminal (leave it running):

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Open **https://localhost:8080** (accept the self-signed certificate warning). Log in with username `admin` and the password above.

> After first login, change the password and delete the initial secret:
> `kubectl -n argocd delete secret argocd-initial-admin-secret`

## 5. Create the Git repo

Create a new **public** repo on GitHub, e.g. `argocd-demo-app`, and clone it:

```bash
export GH_USER=<YOUR_GITHUB_USERNAME>
git clone https://github.com/$GH_USER/argocd-demo-app.git
cd argocd-demo-app
mkdir -p apps/nginx argocd
```

Layout:

```
argocd-demo-app/
├── apps/nginx/
│   ├── deployment.yaml
│   └── service.yaml
└── argocd/
    └── application.yaml
```

**`apps/nginx/deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
```

**`apps/nginx/service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

**`argocd/application.yaml`** (replace `<YOUR_GITHUB_USERNAME>`)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-demo
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<YOUR_GITHUB_USERNAME>/argocd-demo-app.git
    targetRevision: main
    path: apps/nginx
  destination:
    server: https://kubernetes.default.svc
    namespace: demo
  syncPolicy:
    automated:
      prune: true      # delete resources removed from Git
      selfHeal: true   # revert manual drift in the cluster
    syncOptions:
      - CreateNamespace=true
```

Commit and push (GitHub requires a Personal Access Token as the password):

```bash
git add . && git commit -m "Add nginx app and ArgoCD Application" && git push -u origin main
```

> Alternative: use ArgoCD's sample app instead:
> `repoURL: https://github.com/argoproj/argocd-example-apps.git`, `path: guestbook`.

## 6. Register the app with ArgoCD

```bash
kubectl apply -f argocd/application.yaml
kubectl get applications -n argocd
kubectl get pods -n demo
```

In the UI, `nginx-demo` should show **Synced** and **Healthy**.

## 7. GitOps demo: scale via Git

Terminal A, watch the pods:

```bash
kubectl get pods -n demo -w
```

Terminal B, change replicas in Git:

```bash
sed -i 's/replicas: 1/replicas: 3/' apps/nginx/deployment.yaml
git commit -am "Scale nginx to 3 replicas" && git push
```

ArgoCD polls Git every ~3 minutes by default. For an immediate sync, click **Refresh** on the app in the UI (or `argocd app get nginx-demo --refresh` if you have the CLI).

**Bonus: self-heal demo.** Scale manually and watch ArgoCD revert it:

```bash
kubectl scale deployment nginx -n demo --replicas=5
```

### Demo checklist (for recording)

1. Show `kubectl get nodes` (Ready) and the ArgoCD UI at `localhost:8080`.
2. Show the app Synced/Healthy.
3. Edit `replicas` in Git, commit, push (show `git diff`).
4. Click Refresh in ArgoCD, show pods scaling in the UI and terminal.
5. (Optional) Show self-heal reverting a manual `kubectl scale`.

## 8. Troubleshooting

| Symptom | Cause / Fix |
|---|---|
| `kind create cluster` fails with "Cannot connect to the Docker daemon" | Start Docker: `sudo systemctl start docker` or open Docker Desktop. |
| `kubectl apply` of ArgoCD fails: `metadata.annotations: Too long` | Use `--server-side --force-conflicts` as shown in step 3. |
| ArgoCD pods stuck in `Pending` / `ContainerCreating` | Give Docker more RAM/CPU; wait. Check with `kubectl describe pod <pod> -n argocd`. |
| `port-forward` fails with "address already in use" | Use another local port: `8081:443`. |
| `argocd-initial-admin-secret` not found | Already deleted or password changed. Reset it via the ArgoCD docs (patch `argocd-secret`). |
| App stuck at `Unknown` / `ComparisonError` | Check `repoURL`, `path`, `targetRevision`. For private repos add credentials in Settings > Repositories. |
| Git push doesn't trigger a change quickly | Default poll is 3 min. Click Refresh, or configure a webhook. |
| Pods `ImagePullBackOff` | Pre-load the image: `docker pull nginx:1.27 && kind load docker-image nginx:1.27 --name argocd-demo`. |
| Namespace `demo` not created | Ensure `CreateNamespace=true` is under `syncOptions`. |

Useful debugging commands:

```bash
kubectl logs -n argocd deploy/argocd-repo-server
kubectl logs -n argocd statefulset/argocd-application-controller
kubectl describe application nginx-demo -n argocd
```

## 9. Cleanup

```bash
kind delete cluster --name argocd-demo
```

## 10. Going further (production notes)

- Run on a real cluster (EKS/GKE/AKS) and expose ArgoCD via Ingress with TLS instead of port-forward.
- Use app-of-apps or `ApplicationSet` for many apps/environments.
- Configure SSO (OIDC) and RBAC; disable the `admin` user.
- Pin ArgoCD to a version tag instead of `stable`.
- Use Helm/Kustomize overlays per environment.
- Store secrets with Sealed Secrets or External Secrets, never plain in Git.

## 11. Issues hit during a real WSL 2 (Kali) setup

| Symptom | Cause / Fix |
|---|---|
| `docker: command not found` in WSL | Docker isn't installed in the distro. Either enable WSL integration in Docker Desktop, or `sudo apt install -y docker.io && sudo systemctl enable --now docker`. |
| `permission denied ... /var/run/docker.sock` right after install | The shell doesn't have the `docker` group yet. Run `wsl --shutdown` in PowerShell and reopen the terminal (or install `util-linux-extra` and use `newgrp docker`). |
| `kind create cluster` sits on "Ensuring node image" for 30+ min | kind shows no download progress on slow links. Ctrl+C, run `docker pull kindest/node:v1.31.0` (resumable, shows progress), then `kind create cluster --name argocd-demo --image kindest/node:v1.31.0`. |
| `curl: (56) OpenSSL SSL_read: unexpected eof` while downloading a binary | Connection dropped. Delete the partial file and retry with `curl -fL --retry 10 --retry-all-errors -C - -o <file> <url>`. The `argocd` CLI is optional; the UI and kubectl are enough. |
| `git clone https://github.com/<YOUR_USER>/...` fails with `YOUR_USER: No such file` | The placeholder wasn't replaced. Use your real GitHub username. |
| `Password authentication is not supported for Git operations` | GitHub requires a Personal Access Token as the password, not the account password. |
| `403 Permission denied` on `git push` with a token | Token lacks write access. Classic token needs the `repo` scope; fine-grained needs Contents: Read and write on that repo. |
| `This repository moved` message on push | Username capitalization differs from the canonical URL (`Chelly-art` vs `chelly-art`). Harmless, but update the remote and `repoURL` to the canonical form. |
| Browser "Your connection is not private" at https://localhost:8080 | Expected self-signed cert. Click Advanced, then Proceed (or type `thisisunsafe`). |
| `localhost:8080` stops working | The port-forward ended (terminal closed, WSL restarted). Re-run `kubectl port-forward svc/argocd-server -n argocd 8080:443`. |
| Briefly `Error` pods after a manual scale | Self-heal deleting the extra replicas; pods that exceed the 30s termination grace period show `Error`. Harmless. |
