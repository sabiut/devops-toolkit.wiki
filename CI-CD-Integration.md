# CI/CD Integration

Use DevOps Toolkit as a base image for your CI/CD pipelines to get consistent tooling across all jobs.

## GitHub Actions

### Basic Usage

```yaml
name: Deploy Infrastructure

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    container:
      image: sabiut/devops-toolkit:latest

    steps:
      - uses: actions/checkout@v4

      - name: Terraform Plan
        run: |
          cd terraform/
          terraform init
          terraform plan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

### Kubernetes Deployment

```yaml
name: Deploy to Kubernetes

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    container:
      image: sabiut/devops-toolkit:latest

    steps:
      - uses: actions/checkout@v4

      - name: Configure kubectl
        run: |
          mkdir -p ~/.kube
          echo "${{ secrets.KUBECONFIG }}" | base64 -d > ~/.kube/config

      - name: Deploy with Helm
        run: |
          helm upgrade --install myapp ./charts/myapp \
            --namespace production \
            --set image.tag=${{ github.sha }}
```

### Security Scanning

```yaml
name: Security Scan

on:
  pull_request:

jobs:
  scan:
    runs-on: ubuntu-latest
    container:
      image: sabiut/devops-toolkit:latest

    steps:
      - uses: actions/checkout@v4

      - name: Lint Dockerfile
        run: hadolint Dockerfile

      - name: Scan container image
        run: |
          docker build -t myapp:${{ github.sha }} .
          trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:${{ github.sha }}
```

### Multi-Cloud Deployment

```yaml
name: Multi-Cloud Deploy

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        type: choice
        options:
          - aws
          - azure
          - gcp

jobs:
  deploy:
    runs-on: ubuntu-latest
    container:
      image: sabiut/devops-toolkit:latest

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to AWS
        if: ${{ inputs.environment == 'aws' }}
        run: |
          aws configure set aws_access_key_id ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws configure set aws_secret_access_key ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          terraform -chdir=terraform/aws apply -auto-approve

      - name: Deploy to Azure
        if: ${{ inputs.environment == 'azure' }}
        run: |
          az login --service-principal -u ${{ secrets.AZURE_CLIENT_ID }} -p ${{ secrets.AZURE_CLIENT_SECRET }} --tenant ${{ secrets.AZURE_TENANT_ID }}
          terraform -chdir=terraform/azure apply -auto-approve

      - name: Deploy to GCP
        if: ${{ inputs.environment == 'gcp' }}
        run: |
          echo '${{ secrets.GCP_SA_KEY }}' > /tmp/gcp-key.json
          gcloud auth activate-service-account --key-file=/tmp/gcp-key.json
          terraform -chdir=terraform/gcp apply -auto-approve
```

---

## GitLab CI

### Basic Usage

```yaml
image: sabiut/devops-toolkit:latest

stages:
  - validate
  - plan
  - deploy

variables:
  TF_ROOT: terraform/

validate:
  stage: validate
  script:
    - cd $TF_ROOT
    - terraform init -backend=false
    - terraform validate
    - terraform fmt -check

plan:
  stage: plan
  script:
    - cd $TF_ROOT
    - terraform init
    - terraform plan -out=plan.tfplan
  artifacts:
    paths:
      - $TF_ROOT/plan.tfplan

deploy:
  stage: deploy
  script:
    - cd $TF_ROOT
    - terraform apply plan.tfplan
  when: manual
  only:
    - main
```

### Kubernetes with GitLab

```yaml
image: sabiut/devops-toolkit:latest

stages:
  - build
  - deploy

deploy_k8s:
  stage: deploy
  before_script:
    - mkdir -p ~/.kube
    - echo "$KUBECONFIG" | base64 -d > ~/.kube/config
  script:
    - kubectl apply -f k8s/
    - kubectl rollout status deployment/myapp -n production
  environment:
    name: production
```

---

## Jenkins

### Declarative Pipeline

```groovy
pipeline {
    agent {
        docker {
            image 'sabiut/devops-toolkit:latest'
            args '-v /var/run/docker.sock:/var/run/docker.sock'
        }
    }

    environment {
        AWS_ACCESS_KEY_ID = credentials('aws-access-key')
        AWS_SECRET_ACCESS_KEY = credentials('aws-secret-key')
    }

    stages {
        stage('Validate') {
            steps {
                sh '''
                    cd terraform/
                    terraform init
                    terraform validate
                '''
            }
        }

        stage('Plan') {
            steps {
                sh '''
                    cd terraform/
                    terraform plan -out=tfplan
                '''
            }
        }

        stage('Apply') {
            when {
                branch 'main'
            }
            steps {
                sh '''
                    cd terraform/
                    terraform apply -auto-approve tfplan
                '''
            }
        }
    }
}
```

### Kubernetes Deployment

```groovy
pipeline {
    agent {
        docker {
            image 'sabiut/devops-toolkit:latest'
        }
    }

    stages {
        stage('Deploy') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        helm upgrade --install myapp ./charts/myapp \
                            --namespace production \
                            --set image.tag=${BUILD_NUMBER}
                    '''
                }
            }
        }
    }
}
```

---

## CircleCI

```yaml
version: 2.1

jobs:
  terraform:
    docker:
      - image: sabiut/devops-toolkit:latest
    steps:
      - checkout
      - run:
          name: Terraform Init
          command: |
            cd terraform/
            terraform init
      - run:
          name: Terraform Plan
          command: |
            cd terraform/
            terraform plan
      - run:
          name: Terraform Apply
          command: |
            cd terraform/
            terraform apply -auto-approve
          filters:
            branches:
              only: main

  kubernetes:
    docker:
      - image: sabiut/devops-toolkit:latest
    steps:
      - checkout
      - run:
          name: Configure kubectl
          command: |
            echo $KUBECONFIG_DATA | base64 -d > ~/.kube/config
      - run:
          name: Deploy
          command: |
            kubectl apply -f k8s/
            kubectl rollout status deployment/myapp

workflows:
  deploy:
    jobs:
      - terraform
      - kubernetes:
          requires:
            - terraform
```

---

## Azure DevOps

```yaml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

container: sabiut/devops-toolkit:latest

stages:
  - stage: Validate
    jobs:
      - job: TerraformValidate
        steps:
          - checkout: self
          - script: |
              cd terraform/
              terraform init -backend=false
              terraform validate
              terraform fmt -check
            displayName: 'Terraform Validate'

  - stage: Deploy
    dependsOn: Validate
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployInfra
        environment: 'production'
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - script: |
                    cd terraform/
                    terraform init
                    terraform apply -auto-approve
                  displayName: 'Terraform Apply'
                  env:
                    AWS_ACCESS_KEY_ID: $(AWS_ACCESS_KEY_ID)
                    AWS_SECRET_ACCESS_KEY: $(AWS_SECRET_ACCESS_KEY)
```

---

## Drone CI

```yaml
kind: pipeline
type: docker
name: deploy

steps:
  - name: terraform-plan
    image: sabiut/devops-toolkit:latest
    environment:
      AWS_ACCESS_KEY_ID:
        from_secret: aws_access_key
      AWS_SECRET_ACCESS_KEY:
        from_secret: aws_secret_key
    commands:
      - cd terraform/
      - terraform init
      - terraform plan

  - name: terraform-apply
    image: sabiut/devops-toolkit:latest
    environment:
      AWS_ACCESS_KEY_ID:
        from_secret: aws_access_key
      AWS_SECRET_ACCESS_KEY:
        from_secret: aws_secret_key
    commands:
      - cd terraform/
      - terraform apply -auto-approve
    when:
      branch:
        - main

  - name: deploy-k8s
    image: sabiut/devops-toolkit:latest
    environment:
      KUBECONFIG_DATA:
        from_secret: kubeconfig
    commands:
      - echo $KUBECONFIG_DATA | base64 -d > ~/.kube/config
      - helm upgrade --install myapp ./charts/myapp
    when:
      branch:
        - main
```

---

## Best Practices

### 1. Pin Image Versions

For production pipelines, pin to a specific digest or tag:

```yaml
# Using digest (most secure)
image: sabiut/devops-toolkit@sha256:abc123...

# Using version tag
image: sabiut/devops-toolkit:v1.0.0
```

### 2. Use Secrets Properly

Never hardcode credentials. Use your CI/CD platform's secret management:

```yaml
# GitHub Actions
env:
  AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}

# GitLab CI
variables:
  AWS_ACCESS_KEY_ID: $AWS_ACCESS_KEY_ID  # Defined in CI/CD settings
```

### 3. Cache Dependencies

Speed up pipelines by caching:

```yaml
# GitHub Actions
- uses: actions/cache@v3
  with:
    path: |
      ~/.terraform.d/plugin-cache
    key: terraform-${{ hashFiles('**/.terraform.lock.hcl') }}
```

### 4. Use Docker-in-Docker Carefully

When running Docker commands inside the container:

```yaml
# GitHub Actions - mount Docker socket
container:
  image: sabiut/devops-toolkit:latest
  options: --privileged
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
```

### 5. Separate Concerns

Use multiple jobs for different concerns:

```yaml
jobs:
  lint:
    # Linting job
  test:
    # Testing job
  security-scan:
    # Security scanning
  deploy:
    needs: [lint, test, security-scan]
    # Deployment only after all checks pass
```

---

## Common Environment Variables

Set these in your CI/CD secrets:

| Variable | Description |
|----------|-------------|
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key |
| `AWS_REGION` | AWS region (e.g., us-east-1) |
| `AZURE_CLIENT_ID` | Azure service principal ID |
| `AZURE_CLIENT_SECRET` | Azure service principal secret |
| `AZURE_TENANT_ID` | Azure tenant ID |
| `GCP_SA_KEY` | GCP service account JSON key |
| `KUBECONFIG` | Base64-encoded kubeconfig file |
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub password/token |
