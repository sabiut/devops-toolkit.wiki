# Tools Reference

DevOps Toolkit includes 25+ essential tools organized by category.

## Container & Orchestration

| Tool | Command | Description |
|------|---------|-------------|
| Docker CLI | `docker` | Container management |
| Docker Compose | `docker compose` | Multi-container applications |
| kubectl | `kubectl`, `k` | Kubernetes CLI |
| Helm | `helm` | Kubernetes package manager |
| k9s | `k9s` | Terminal UI for Kubernetes |
| k3d | `k3d` | Lightweight Kubernetes in Docker |
| stern | `stern` | Multi-pod log tailing |
| kubectx | `kubectx` | Quick context switching |
| kubens | `kubens` | Quick namespace switching |
| lazydocker | `lazydocker` | Docker terminal UI |
| dive | `dive` | Docker image layer explorer |

## Infrastructure as Code

| Tool | Command | Description |
|------|---------|-------------|
| Terraform | `terraform`, `tf` | Infrastructure provisioning |
| Packer | `packer` | Machine image builder |
| Ansible | `ansible`, `ansible-playbook` | Configuration management |
| Ansible Lint | `ansible-lint` | Ansible best practices checker |

## Cloud CLIs

| Tool | Command | Description |
|------|---------|-------------|
| AWS CLI v2 | `aws` | Amazon Web Services |
| Azure CLI | `az` | Microsoft Azure |
| Google Cloud CLI | `gcloud` | Google Cloud Platform |

## CI/CD & Git

| Tool | Command | Description |
|------|---------|-------------|
| Git | `git`, `g` | Version control |
| GitHub CLI | `gh` | GitHub operations |
| ArgoCD CLI | `argocd` | GitOps continuous delivery |

## Security & Linting

| Tool | Command | Description |
|------|---------|-------------|
| Trivy | `trivy` | Vulnerability scanner |
| Hadolint | `hadolint` | Dockerfile linter |

## Utilities

| Tool | Command | Description |
|------|---------|-------------|
| jq | `jq` | JSON processor |
| yq | `yq` | YAML processor |
| vim | `vim` | Text editor |
| neovim | `nvim` | Modern vim |
| tmux | `tmux` | Terminal multiplexer |
| curl | `curl` | HTTP client |
| wget | `wget` | File downloader |
| nmap | `nmap` | Network scanner |
| tcpdump | `tcpdump` | Packet analyzer |
| mtr | `mtr` | Network diagnostic |
| htop | `htop` | Process viewer |
| btop | `btop` | Resource monitor |
| tree | `tree` | Directory listing |

## Built-in Aliases

The toolkit includes helpful aliases for common commands:

### Kubernetes Aliases
```bash
k       → kubectl
kgp     → kubectl get pods
kgs     → kubectl get svc
kgd     → kubectl get deployments
kga     → kubectl get all
kl      → kubectl logs -f
kx      → kubectl exec -it
```

### Docker Aliases
```bash
d       → docker
dps     → docker ps
dpsa    → docker ps -a
di      → docker images
drmi    → docker rmi
drmif   → docker rmi -f
```

### Terraform Aliases
```bash
tf      → terraform
tfi     → terraform init
tfp     → terraform plan
tfa     → terraform apply
tfd     → terraform destroy
tff     → terraform fmt
tfv     → terraform validate
```

### Git Aliases
```bash
g       → git
gs      → git status
gc      → git commit
gp      → git push
gl      → git pull
gd      → git diff
gb      → git branch
gco     → git checkout
```
