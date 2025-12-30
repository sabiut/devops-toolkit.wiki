# Configuration

Customize your DevOps Toolkit environment.

## Credential Mounting

By default, the toolkit expects credentials to be mounted from your host system.

### AWS Credentials
```bash
# Mounts ~/.aws directory (read-only)
-v ~/.aws:/root/.aws:ro
```

Your `~/.aws/credentials` and `~/.aws/config` will be available inside the container.

### Kubernetes Config
```bash
# Mounts ~/.kube directory (read-only)
-v ~/.kube:/root/.kube:ro
```

All your kubectl contexts will be available.

### Google Cloud
```bash
# Mounts gcloud config (read-only)
-v ~/.config/gcloud:/root/.config/gcloud:ro
```

### Azure
```bash
# Mounts Azure config (read-only)
-v ~/.azure:/root/.azure:ro
```

### SSH Keys
```bash
# Mounts SSH keys (read-only)
-v ~/.ssh:/root/.ssh:ro
```

### Git Config
```bash
# Mounts git configuration (read-only)
-v ~/.gitconfig:/root/.gitconfig:ro
```

## Docker-in-Docker

To use Docker commands inside the container, mount the Docker socket:

```bash
-v /var/run/docker.sock:/var/run/docker.sock
```

**Security Note**: This gives the container full access to your Docker daemon.

## Environment Variables

### Terminal
```bash
-e TERM=xterm-256color
```

### AWS
```bash
-e AWS_PROFILE=production
-e AWS_REGION=us-east-1
-e AWS_PAGER=        # Disable paging
```

### Kubernetes
```bash
-e KUBECONFIG=/root/.kube/custom-config
```

## Custom Shell Configuration

### Override .bashrc
```bash
-v /path/to/custom/.bashrc:/root/.bashrc
```

### Override .vimrc
```bash
-v /path/to/custom/.vimrc:/root/.vimrc
```

## Docker Compose Profiles

The included `docker-compose.yml` provides pre-configured profiles:

### Default (Full)
```bash
docker compose run --rm devops-toolkit
```
Mounts all credentials.

### Minimal
```bash
docker compose --profile minimal run --rm devops-toolkit-minimal
```
No credentials mounted, just workspace and Docker socket.

### AWS Only
```bash
docker compose --profile aws run --rm devops-toolkit-aws
```
Only AWS, SSH, and Git credentials.

### Kubernetes Only
```bash
docker compose --profile k8s run --rm devops-toolkit-k8s
```
Only Kubernetes, SSH, and Git credentials.

## Persistent Storage

For data that should persist between container runs:

```bash
# Create named volumes
docker volume create devops-toolkit-data

# Mount the volume
docker run -it --rm \
  -v devops-toolkit-data:/data \
  sabiut/devops-toolkit
```

## Custom Aliases

Add your own aliases by creating a custom `.bashrc`:

```bash
# ~/.devops-toolkit-bashrc
source /root/.bashrc  # Include defaults

# Your custom aliases
alias myapp='kubectl -n my-namespace'
alias prod='kubectx production && kubens default'
```

Then mount it:
```bash
-v ~/.devops-toolkit-bashrc:/root/.bashrc
```

## Resource Limits

For resource-constrained environments:

```bash
docker run -it --rm \
  --memory=2g \
  --cpus=2 \
  sabiut/devops-toolkit
```

## Network Configuration

### Use Host Network
```bash
docker run -it --rm --network host sabiut/devops-toolkit
```

### Custom DNS
```bash
docker run -it --rm --dns 8.8.8.8 sabiut/devops-toolkit
```

## Building Custom Images

Extend the base image with your own tools:

```dockerfile
FROM sabiut/devops-toolkit:latest

# Add custom tools
RUN apt-get update && apt-get install -y your-tool

# Add custom configurations
COPY custom-config /root/.config/

# Set custom defaults
ENV MY_SETTING=value
```

Build and use:
```bash
docker build -t my-devops-toolkit .
docker run -it --rm my-devops-toolkit
```
