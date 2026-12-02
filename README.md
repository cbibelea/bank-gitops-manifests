# bank-gitops-manifests

GitOps repository for the Secure Bank application. Contains Kubernetes manifests deployed via Argo CD.

## Structure

```
k8s/
├── deployment.yaml      # Bank app Deployment
├── service.yaml         # Bank app Service
└── namespace.yaml       # Kubernetes namespace
```

## Deployment

Manifests are automatically synchronized by Argo CD. Image tags are updated by the CI pipeline in `bank-app-source`.

## Image Updates

The CI pipeline in `bank-app-source` updates the image tag here on every successful ECR push. The commit SHA from the app source becomes the image tag, ensuring immutable, traceable deployments.
