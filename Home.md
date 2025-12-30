# DevOps Toolkit

A comprehensive Docker image packed with essential DevOps tools for cloud infrastructure management, container orchestration, and CI/CD workflows.

## Why DevOps Toolkit?

Setting up a DevOps workstation typically requires:
- Installing dozens of CLI tools manually
- Managing version conflicts between tools
- Configuring each tool individually
- Repeating this process on every new machine

**DevOps Toolkit solves this** by providing a ready-to-use container with 25+ pre-configured tools that works identically across any system with Docker.

## Quick Links

- [[Installation]] - Get started in minutes
- [[Tools Reference]] - Complete list of included tools
- [[Use Cases]] - Real-world scenarios and examples
- [[Configuration]] - Customizing your environment
- [[Contributing]] - How to contribute

## Key Features

| Feature | Description |
|---------|-------------|
| **Multi-Cloud Ready** | AWS, Azure, and GCP CLIs pre-installed |
| **Kubernetes Native** | kubectl, helm, k9s, and more |
| **Infrastructure as Code** | Terraform, Packer, Ansible |
| **Security Built-in** | Trivy scanner, Hadolint linter |
| **Developer Friendly** | Git, vim, neovim, tmux configured |
| **Multi-Architecture** | Runs on AMD64 and ARM64 |

## Getting Started

```bash
# Quick start
docker run -it --rm sabiut/devops-toolkit

# With your project and credentials
docker run -it --rm \
  -v $(pwd):/workspace \
  -v ~/.aws:/root/.aws:ro \
  -v ~/.kube:/root/.kube:ro \
  sabiut/devops-toolkit
```

See the [[Installation]] page for detailed setup instructions.
