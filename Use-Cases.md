# Use Cases

Real-world scenarios where DevOps Toolkit shines.

## 1. Daily Kubernetes Management

### Scenario
You manage multiple Kubernetes clusters across different environments (dev, staging, production) and need to quickly switch between them, monitor workloads, and debug issues.

### Solution
```bash
# Start the toolkit
devops-toolkit

# Switch between clusters easily
kubectx production-cluster
kubens my-app

# Launch the visual dashboard
k9s

# Tail logs from multiple pods
stern my-app --since 1h

# Quick pod inspection
kgp -o wide
kl my-app-pod-xyz
```

### Benefits
- All Kubernetes tools in one place
- No need to install kubectl, k9s, stern separately
- Consistent versions across your team

---

## 2. Multi-Cloud Infrastructure Management

### Scenario
Your organization uses AWS for compute, GCP for ML workloads, and Azure for some legacy services. You need to manage infrastructure across all three.

### Solution
```bash
# Start with all cloud credentials mounted
devops-toolkit

# AWS operations
aws ec2 describe-instances --region us-east-1
aws s3 ls

# GCP operations
gcloud compute instances list
gcloud container clusters list

# Azure operations
az vm list
az aks list
```

### Benefits
- All three cloud CLIs pre-installed
- Credentials mounted read-only for security
- Same environment regardless of your host OS

---

## 3. Terraform Workflow

### Scenario
You're developing Terraform configurations and need a consistent environment for planning and applying changes.

### Solution
```bash
# Navigate to your terraform project
cd /workspace/terraform/production

# Initialize and plan
tfi                    # terraform init
tfp                    # terraform plan
tfv                    # terraform validate

# Format your code
tff -recursive         # terraform fmt

# Apply when ready
tfa -auto-approve      # terraform apply
```

### Benefits
- Terraform always available, no version mismatches
- Packer included for image building
- Consistent environment across team members

---

## 4. CI/CD Pipeline Development

### Scenario
You're setting up GitOps with ArgoCD and need to manage applications, sync deployments, and troubleshoot pipeline issues.

### Solution
```bash
# Login to ArgoCD
argocd login argocd.example.com

# List applications
argocd app list

# Sync an application
argocd app sync my-app

# Check application health
argocd app get my-app

# Work with GitHub
gh pr list
gh pr create --title "Feature: new deployment" --body "Description"
gh run list
```

### Benefits
- ArgoCD and GitHub CLIs pre-installed
- Easy GitOps workflow management
- Integrated with your git credentials

---

## 5. Security Scanning

### Scenario
Before deploying container images, you need to scan them for vulnerabilities and ensure Dockerfiles follow best practices.

### Solution
```bash
# Scan a container image
trivy image nginx:latest
trivy image my-registry/my-app:v1.0.0

# Scan for critical vulnerabilities only
trivy image --severity CRITICAL nginx:latest

# Lint your Dockerfile
hadolint Dockerfile
hadolint --ignore DL3008 Dockerfile

# Explore image layers
dive nginx:latest
```

### Benefits
- Security scanning before deployment
- Dockerfile best practices enforcement
- Image layer analysis for optimization

---

## 6. Local Kubernetes Development

### Scenario
You want to test Kubernetes manifests locally before deploying to production clusters.

### Solution
```bash
# Create a local k3d cluster
k3d cluster create dev-cluster

# Deploy your application
kubectl apply -f k8s/

# Test with k9s
k9s

# Clean up when done
k3d cluster delete dev-cluster
```

### Benefits
- Full Kubernetes cluster in seconds
- Test manifests before production deployment
- No cloud costs for development

---

## 7. Docker Image Analysis

### Scenario
Your Docker images are too large and you need to optimize them by understanding what's taking up space.

### Solution
```bash
# Analyze image layers
dive my-app:latest

# Interactive exploration shows:
# - Layer sizes
# - Files added/modified in each layer
# - Wasted space
# - Efficiency score

# Use lazydocker for container management
lazydocker
```

### Benefits
- Visual layer analysis
- Identify wasted space
- Optimize image size

---

## 8. Ansible Configuration Management

### Scenario
You're managing server configurations with Ansible and need to develop and test playbooks.

### Solution
```bash
# Lint your playbooks first
ansible-lint playbook.yml

# Check syntax
ansible-playbook --syntax-check playbook.yml

# Dry run
ansible-playbook -i inventory playbook.yml --check

# Run the playbook
ansible-playbook -i inventory playbook.yml
```

### Benefits
- Ansible and ansible-lint included
- Python environment ready
- SSH keys mounted for remote access

---

## 9. Onboarding New Team Members

### Scenario
A new DevOps engineer joins the team and needs to get productive quickly without spending days setting up tools.

### Solution
```bash
# One command to get started
docker run -it --rm \
  -v $(pwd):/workspace \
  -v ~/.aws:/root/.aws:ro \
  -v ~/.kube:/root/.kube:ro \
  sabiut/devops-toolkit

# Everything is ready to use
terraform --version
kubectl version --client
aws --version
```

### Benefits
- Zero setup time
- Consistent tooling across team
- Same versions for everyone
- Works on Mac, Linux, and Windows (WSL)

---

## 10. Emergency Debugging

### Scenario
Production is down at 2 AM and you need to quickly debug from your laptop, which may not have all the tools installed.

### Solution
```bash
# Quick access to all tools
docker run -it --rm \
  -v ~/.kube:/root/.kube:ro \
  sabiut/devops-toolkit

# Start debugging
kubectx production
k9s

# Check logs
stern critical-service --since 30m

# Network debugging
nmap -p 443 api.example.com
tcpdump -i any port 443
```

### Benefits
- All debugging tools available instantly
- No "I don't have that tool installed"
- Network utilities included
