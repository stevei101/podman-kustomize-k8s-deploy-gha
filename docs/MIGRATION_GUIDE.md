# Migration Guide: Extracting Podman/Kustomize/K8s Code (FR 009)

This guide documents the migration of Podman container build configurations, Kustomize Kubernetes deployment patterns, and related GitHub Actions workflows from `product-baseline-opensource` to the centralized `podman-kustomize-k8s-deploy-gha` repository.

## Overview

**Feature Request**: FR 009  
**Goal**: Extract Podman container builds, Kustomize Kubernetes deployments, and GitHub Actions workflows into a new sub-repository in the `stevei101` GitHub organization.

## What Was Extracted

### From `stevei101/product-baseline-opensource`

#### Podman Files
- `src/podman-compose.yml` → `podman-kustomize-k8s-deploy-gha/podman/podman-compose.yml`
- `src/PODMAN_SETUP_GUIDE.md` → `podman-kustomize-k8s-deploy-gha/podman/PODMAN_SETUP_GUIDE.md`
- `src/PODMAN_QUICK_START.md` → `podman-kustomize-k8s-deploy-gha/podman/PODMAN_QUICK_START.md`

#### Kubernetes/Kustomize Files
- `src/k8s/manifests/` → `podman-kustomize-k8s-deploy-gha/k8s/manifests/`
- `kustomize_plan.md` → `podman-kustomize-k8s-deploy-gha/kustomize/kustomize_plan.md`

#### GitHub Actions Workflows
- `.github/workflows/docker-build.yml` → `podman-kustomize-k8s-deploy-gha/.github/workflows/podman-build.yml`
- `.github/workflows/helm-deploy.yml` → `podman-kustomize-k8s-deploy-gha/.github/workflows/k8s-deploy.yml`

## New Repository Structure

```
stevei101/podman-kustomize-k8s-deploy-gha/
├── .github/
│   └── workflows/
│       ├── podman-build.yml          # Podman container build workflow
│       └── k8s-deploy.yml            # Kubernetes deployment workflow
├── podman/
│   ├── podman-compose.yml            # Podman Compose configuration
│   ├── PODMAN_SETUP_GUIDE.md         # Comprehensive setup guide
│   └── PODMAN_QUICK_START.md         # Quick start guide
├── kustomize/
│   ├── kustomize_plan.md             # Kustomize adoption plan
│   └── base/                          # Base Kustomize configs (to be added)
├── k8s/
│   └── manifests/                     # Kubernetes manifest examples
├── docs/
│   └── MIGRATION_GUIDE.md            # This file
└── README.md                          # Main repository documentation
```

## Migration Steps

### Step 1: Create the New Repository

1. Create a new repository `stevei101/podman-kustomize-k8s-deploy-gha` on GitHub
2. Initialize with the extracted code from this branch
3. Set up repository secrets (if needed for testing)

### Step 2: Update Project Repositories

#### For `stevei101/product-baseline-opensource`

1. **Update workflows to reference the new repository** (optional):
   - Keep local workflows for now, or
   - Switch to reusable workflows from the new repo

2. **Remove or archive extracted files** (optional):
   ```bash
   # Option 1: Remove completely
   rm -rf src/podman-compose.yml src/PODMAN_*.md
   rm -rf src/k8s/
   
   # Option 2: Keep as reference (add to .gitignore)
   echo "src/podman-compose.yml" >> .gitignore
   ```

3. **Update documentation** to reference the new repository

### Step 3: Use Reusable Workflows

#### Option A: Use Reusable Workflows (Recommended)

Create or update `.github/workflows/build.yml` in your project:

```yaml
name: Build Containers

on:
  push:
    branches: [ main ]
    paths: ['src/**']

jobs:
  build:
    uses: stevei101/podman-kustomize-k8s-deploy-gha/.github/workflows/podman-build.yml@main
    secrets:
      GCP_PROJECT_ID: ${{ secrets.GCP_PROJECT_ID }}
      WIF_PROVIDER: ${{ secrets.WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.WIF_SERVICE_ACCOUNT }}
```

#### Option B: Copy and Customize

1. Copy workflows to your project:
   ```bash
   cp podman-kustomize-k8s-deploy-gha/.github/workflows/*.yml <your-project>/.github/workflows/
   ```

2. Customize paths and configurations for your project

### Step 4: Set Up Podman Locally

1. **Copy Podman configuration**:
   ```bash
   cp podman-kustomize-k8s-deploy-gha/podman/podman-compose.yml <your-project>/
   ```

2. **Follow setup guide**:
   - Read `podman-kustomize-k8s-deploy-gha/podman/PODMAN_SETUP_GUIDE.md`
   - Configure environment variables
   - Test locally with `podman-compose up`

### Step 5: Set Up Kustomize

1. **Copy Kubernetes manifests**:
   ```bash
   cp -r podman-kustomize-k8s-deploy-gha/k8s/ <your-project>/k8s/
   ```

2. **Create Kustomize structure**:
   ```bash
   mkdir -p kustomize/{base,overlays/{development,staging,production}}
   ```

3. **Follow Kustomize plan**:
   - Read `podman-kustomize-k8s-deploy-gha/kustomize/kustomize_plan.md`
   - Set up base and overlays
   - Deploy with `kubectl apply -k`

## Benefits of This Migration

1. **Reusability**: Use Podman/Kustomize patterns across multiple projects
2. **Standardization**: Consistent container build and deployment practices
3. **Maintainability**: Update workflows once, apply to all projects
4. **Discoverability**: Easy to find and adopt best practices
5. **Modularity**: Mix and match components as needed

## Rollback Plan

If issues arise, you can rollback by:

1. Restore original files in `product-baseline-opensource`
2. Revert workflow changes
3. Continue using local configurations

## Future Enhancements

- Create more reusable workflow templates
- Add Helm chart examples
- Create Kustomize base configurations
- Add examples for different project types
- Automate workflow updates across projects

## Questions or Issues?

If you encounter issues during migration:

1. Check the new repository workflows
2. Verify all secrets are configured correctly
3. Ensure Podman/Kustomize are installed locally
4. Review workflow logs for specific errors

## Related Documentation

- [Main README](../README.md)
- [Podman Setup Guide](../podman/PODMAN_SETUP_GUIDE.md)
- [Kustomize Plan](../kustomize/kustomize_plan.md)

