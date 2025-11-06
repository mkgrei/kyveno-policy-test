# Test Resources

This directory contains test resources to validate Kyverno policies.

## Valid Tests (Should Pass)

Located in `valid/`:

- `good-pod.yaml` - A properly configured pod with all required labels, approved registry, version tag, and resource limits
- `busybox-pod.yaml` - Another valid pod with different image from approved registry

## Invalid Tests (Should Be Rejected)

Located in `invalid/`:

- `missing-labels.yaml` - Missing required labels (app.kubernetes.io/name and app.kubernetes.io/instance)
- `bad-registry.yaml` - Using an unapproved registry (quay.io)
- `no-resource-limits.yaml` - Missing resource limits
- `latest-tag.yaml` - Using the forbidden 'latest' tag
- `no-tag.yaml` - Missing image tag completely

## Expected Behavior

When running the test workflow:
1. Valid resources should be created successfully
2. Invalid resources should be rejected by Kyverno admission webhook
3. The workflow logs will show which policies blocked which resources
