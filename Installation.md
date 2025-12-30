# Installation

## Prerequisites

- Docker installed on your system
- (Optional) Cloud credentials configured locally

## Method 1: CLI Wrapper (Recommended)

The CLI wrapper provides the easiest experience with automatic credential mounting.

```bash
# Download and install the wrapper
curl -fsSL https://raw.githubusercontent.com/sabiut/devops-toolkit/main/devops-toolkit -o /usr/local/bin/devops-toolkit
chmod +x /usr/local/bin/devops-toolkit

# Start interactive shell
devops-toolkit

# Run specific commands
devops-toolkit exec terraform plan
devops-toolkit exec k9s
```

### Wrapper Commands

| Command | Description |
|---------|-------------|
| `devops-toolkit` | Start interactive shell |
| `devops-toolkit exec <cmd>` | Run a command |
| `devops-toolkit update` | Pull latest image |
| `devops-toolkit verify` | Verify all tools |
| `devops-toolkit help` | Show help |

### Wrapper Options

| Option | Description |
|--------|-------------|
| `--no-creds` | Don't mount cloud credentials |
| `--no-workdir` | Don't mount current directory |

## Method 2: Docker Directly

```bash
# Pull the image
docker pull sabiut/devops-toolkit:latest

# Basic usage
docker run -it --rm sabiut/devops-toolkit

# Full setup with all credentials
docker run -it --rm \
  -v $(pwd):/workspace \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v ~/.aws:/root/.aws:ro \
  -v ~/.kube:/root/.kube:ro \
  -v ~/.config/gcloud:/root/.config/gcloud:ro \
  -v ~/.azure:/root/.azure:ro \
  -v ~/.ssh:/root/.ssh:ro \
  -v ~/.gitconfig:/root/.gitconfig:ro \
  sabiut/devops-toolkit
```

## Method 3: Docker Compose

Create or use the provided `docker-compose.yml`:

```bash
# Clone the repository
git clone https://github.com/sabiut/devops-toolkit.git
cd devops-toolkit

# Start with full credentials
docker compose run --rm devops-toolkit

# AWS-focused environment
docker compose --profile aws run --rm devops-toolkit-aws

# Kubernetes-focused environment
docker compose --profile k8s run --rm devops-toolkit-k8s

# Minimal (no credentials)
docker compose --profile minimal run --rm devops-toolkit-minimal
```

## Verifying Installation

After installation, verify all tools are working:

```bash
devops-toolkit verify
# or
docker run --rm sabiut/devops-toolkit /usr/local/scripts/verify-tools.sh
```

You should see output confirming all 27 tools are installed and working.
