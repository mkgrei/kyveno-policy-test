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

## Example Policies Included

- Require labels policy
- Container image restrictions
- Resource quotas enforcement
