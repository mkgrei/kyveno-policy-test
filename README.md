# Kyverno Policy Test Playground

This repository provides a playground for testing Kyverno policies with automated workflows.

## Structure

- `policies/` - Kyverno policy definitions
- `tests/` - Test resources (both valid and invalid) to verify policy behavior
- `helm/` - Helm values files for Kyverno deployment
- `.github/workflows/` - GitHub Actions workflows

## Workflows

### 1. Manual Kind Cluster Testing (`test-policies-kind.yml`)
- Manually triggered workflow
- Provisions a Kind (Kubernetes in Docker) cluster
- Deploys Kyverno using Helm
- Applies policies from the `policies/` folder
- Applies test resources from the `tests/` folder
- Some tests are designed to be rejected to validate policy enforcement

### 2. Kyverno CLI Validation (`validate-policies.yml`)
- Validates policies using the Kyverno CLI
- Tests policies without requiring a full cluster
- Follows Kyverno official documentation best practices

## Getting Started

1. Add your Kyverno policies to the `policies/` folder
2. Add test resources to the `tests/` folder
3. Run the workflows to test your policies

## Policies Included

### Validation Policies (Enforce mode)
- **require-labels** - Ensures Pods have required labels (`app.kubernetes.io/name` and `app.kubernetes.io/instance`)
- **disallow-latest-tag** - Prevents use of 'latest' tag in container images
- **restrict-image-registries** - Restricts container images to approved registries
- **require-resource-limits** - Enforces resource limits on containers

### Mutation Policies (Automatic modification)
- **add-default-labels** - Automatically adds default labels (`app.kubernetes.io/managed-by: kyverno`, `environment: dev`)
- **add-safe-to-evict** - Adds cluster-autoscaler safe-to-evict annotation to Pods
- **add-default-network-policy** - Adds default network-policy label for NetworkPolicy selection

## Technical Details

- **Kyverno Version**: 3.2.6 (Helm chart)
- **Kyverno CLI Version**: 1.12.5
- **Kubernetes**: Compatible with Kind clusters (latest stable)

## Testing

The repository includes two types of test resources:

- `tests/valid/` - Resources that should pass all validation policies
- `tests/invalid/` - Resources that should be rejected by validation policies

Mutation policies will automatically modify Pods during creation, adding default labels and annotations.
