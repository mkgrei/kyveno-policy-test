# Kyverno Policies

This directory contains Kyverno ClusterPolicies for enforcing best practices and security standards.

## Policies

### 1. Require Labels (`require-labels.yaml`)
- **Category**: Best Practices
- **Severity**: Medium
- **Description**: Ensures all Pods have required labels:
  - `app.kubernetes.io/name`
  - `app.kubernetes.io/instance`
- **Action**: Enforce (blocks non-compliant resources)

### 2. Restrict Image Registries (`restrict-image-registries.yaml`)
- **Category**: Security
- **Severity**: High
- **Description**: Restricts container images to approved registries:
  - docker.io
  - gcr.io
  - ghcr.io
  - Common images like nginx and busybox
- **Action**: Enforce (blocks non-compliant resources)

### 3. Require Resource Limits (`require-resource-limits.yaml`)
- **Category**: Best Practices
- **Severity**: Medium
- **Description**: Ensures all containers have CPU and memory limits defined
- **Action**: Enforce (blocks non-compliant resources)

### 4. Disallow Latest Tag (`disallow-latest-tag.yaml`)
- **Category**: Best Practices
- **Severity**: Medium
- **Description**: Prevents use of 'latest' tag or missing tags on container images
- **Action**: Enforce (blocks non-compliant resources)

## Adding New Policies

To add a new policy:

1. Create a YAML file in this directory
2. Follow the Kyverno policy structure
3. Add appropriate annotations for documentation
4. Create corresponding test resources in the `tests/` directory
5. Run the validation workflow to ensure the policy works correctly
