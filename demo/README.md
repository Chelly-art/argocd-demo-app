# GitOps Demo: Git commit scales the pods

A change to `replicas` in Git is picked up and applied by ArgoCD, with no `kubectl scale` run by hand.

## 1. Change replicas in Git (2 → 3) and push
```bash
sed -i 's/replicas: 2/replicas: 3/' apps/nginx/deployment.yaml
git diff
git commit -am "Scale nginx to 3 replicas (demo)"
git push
```
![Git change and push](01-git-change.png)

## 2. ArgoCD syncs automatically
The app shows **Synced** and **Sync OK** to commit `3c6408e` ("Scale nginx to 3 replicas (demo)").
![ArgoCD synced](02-argocd-synced.png)

## 3. A new pod starts
```bash
kubectl get pods -n demo -w
```
![Pods scaling](03-pods-scaling.png)

## 4. The cluster now runs 3 pods
```bash
kubectl get pods -n demo
```
![Pods scaled to 3](04-pods-scaled.png)

## Bonus: self-heal
`kubectl scale deployment nginx -n demo --replicas=5` is reverted by ArgoCD back to the value in Git (3), because `selfHeal: true` is set in the Application.
