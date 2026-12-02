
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
| Briefly `Error` pods after a manual scale | Self-heal deleting the extra replicas; pods that exceed the 30s termination grace period show `Error`. Harmless. |
