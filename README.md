# Podman + Kustomize + K8s Deploy with GHA

A reusable repository containing GitHub Actions workflows, Podman container build configurations, and Kustomize-based Kubernetes deployment patterns for the `stevei101` GitHub organization.

## Overview

This repository was created as part of **FR 009** to extract and centralize:
- **Podman container builds** - OCI-compliant container image building
- **Kustomize Kubernetes deployments** - Declarative K8s configuration management
- **GitHub Actions workflows** - Automated CI/CD pipelines

### Benefits

- ✅ **Reusable**: Use these workflows and configurations across multiple projects
- ✅ **Standardized**: Consistent container build and deployment practices
- ✅ **Modular**: Mix and match components as needed
- ✅ **Well-Documented**: Comprehensive guides and examples

## Repository Structure

```
podman-kustomize-k8s-deploy-gha/
├── .github/
│   └── workflows/
│       ├── podman-build.yml          # Podman container build workflow
│       └── k8s-deploy.yml            # Kubernetes deployment workflow
├── podman/
│   ├── podman-compose.yml           # Podman Compose configuration
│   ├── PODMAN_SETUP_GUIDE.md        # Comprehensive setup guide
│   └── PODMAN_QUICK_START.md        # Quick start guide
├── kustomize/
│   ├── kustomize_plan.md            # Kustomize adoption plan
│   └── base/                        # Base Kustomize configurations
├── k8s/
│   └── manifests/                   # Kubernetes manifest examples
├── docs/
│   └── MIGRATION_GUIDE.md          # Migration guide from product-baseline
└── README.md                        # This file
```

## Quick Start

### Using Podman for Container Builds

1. **Copy the Podman workflow** to your project:
   ```bash
   cp .github/workflows/podman-build.yml <your-project>/.github/workflows/
   ```

2. **Configure your project**:
   - Update paths in the workflow to match your project structure
   - Set up GCP Artifact Registry secrets
   - Configure Workload Identity Federation

3. **Use Podman Compose locally**:
   ```bash
   cp podman/podman-compose.yml <your-project>/
   podman-compose up
   ```

### Using Kustomize for K8s Deployments

1. **Set up Kustomize base**:
   ```bash
   mkdir -p kustomize/base
   # Add your base Kubernetes manifests
   ```

2. **Create environment overlays**:
   ```bash
   mkdir -p kustomize/overlays/{development,staging,production}
   ```

3. **Deploy with kubectl**:
   ```bash
   kubectl apply -k kustomize/overlays/development
   ```

## Components

### Podman Container Builds

**Location**: `podman/`

- **podman-compose.yml**: Multi-service container orchestration
- **PODMAN_SETUP_GUIDE.md**: Complete setup and usage guide
- **PODMAN_QUICK_START.md**: Quick reference for common tasks

**Features**:
- Development, test, and production profiles
- Multi-stage builds for optimization
- Health checks and dependency management
- Volume and network configuration

### Kustomize Kubernetes Deployments

**Location**: `kustomize/` and `k8s/`

- **kustomize_plan.md**: Strategy for adopting Kustomize
- **k8s/manifests/**: Example Kubernetes manifests
- Base and overlay patterns for environment-specific configs

**Features**:
- Environment-specific overlays (dev, staging, prod)
- Resource patching and customization
- Secret generation
- Dependency management

### GitHub Actions Workflows

**Location**: `.github/workflows/`

#### `podman-build.yml`
- Builds container images using Podman
- Pushes to Google Artifact Registry
- Supports multiple services (backend, frontend)
- Tags images with `latest` and commit SHA

#### `k8s-deploy.yml`
- Deploys to Kubernetes using Helm or Kustomize
- Supports multiple environments
- Includes validation and rollback capabilities
- Integrates with GKE

## Usage Examples

### Example 1: Build Containers with Podman

```yaml
# In your project's workflow
jobs:
  build:
    uses: stevei101/podman-kustomize-k8s-deploy-gha/.github/workflows/podman-build.yml@main
    secrets:
      GCP_PROJECT_ID: ${{ secrets.GCP_PROJECT_ID }}
      WIF_PROVIDER: ${{ secrets.WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.WIF_SERVICE_ACCOUNT }}
```

### Example 2: Deploy to Kubernetes

```yaml
# In your project's workflow
jobs:
  deploy:
    uses: stevei101/podman-kustomize-k8s-deploy-gha/.github/workflows/k8s-deploy.yml@main
    with:
      environment: production
      image_tag: ${{ github.sha }}
    secrets:
      GCP_PROJECT_ID: ${{ secrets.GCP_PROJECT_ID }}
      WIF_PROVIDER: ${{ secrets.WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.WIF_SERVICE_ACCOUNT }}
```

## Prerequisites

### For Podman Builds
- Google Cloud Project with Artifact Registry
- Workload Identity Federation configured
- Podman installed (for local development)

### For Kubernetes Deployments
- GKE cluster or Kubernetes cluster access
- `kubectl` configured
- Kustomize installed (or use `kubectl apply -k`)

## Required Secrets

Configure these secrets in your project repository:

- `GCP_PROJECT_ID` - Google Cloud Project ID
- `WIF_PROVIDER` - Workload Identity Federation provider
- `WIF_SERVICE_ACCOUNT` - WIF service account email
- `GCP_SA_KEY` - (Optional) Service account key (fallback)

## Migration from product-baseline-opensource

If you're migrating from `product-baseline-opensource`, see:
- [Migration Guide](docs/MIGRATION_GUIDE.md)

## Contributing

When adding new patterns or workflows:

1. Follow existing structure and naming conventions
2. Update documentation
3. Add examples for common use cases
4. Test workflows in a sample project

## Related Repositories

- **Template Repository**: [stevei101/ibm-template-project](https://github.com/stevei101/ibm-template-project) - Template for new projects
- **Infrastructure**: `stevei101/infrastructure` - Terraform and infrastructure code (FR 008)
- **Source Project**: `stevei101/product-baseline-opensource` - Where this code was extracted from

## License

This repository follows the same license as the parent organization's projects.

