---
name: bank-gitops-manifests-context
description: "Context and workflow for Secure GitOps Bank Kubernetes manifests, Kustomize, Argo CD, application deployment and External Secrets Operator."
---

# bank-gitops-manifests repository context

## Ownership and workflow

This repository owns Kubernetes desired state. `bank-app-source` owns the app and CI; `bank-infra-iac` owns AWS infrastructure and IAM. The delivery path is application CI -> ECR image tagged with commit SHA -> CI updates `base/deployment.yaml` -> Argo CD syncs `overlays/dev` to EKS.

The user is learning DevOps and currently prefers to make changes themselves. Guide one step at a time and wait for their results unless they explicitly delegate. Never print secret values or ask the user to paste them.

## Repository implementation

- `argocd-app.yaml` defines application `bank-app` in `argocd`, tracking `main` and `overlays/dev`, targeting `default`, with automated sync, prune and self-heal.
- `overlays/dev/kustomization.yaml` includes `../../base` and `../../secrets` and overrides `bank-app` to one replica. `base/kustomization.yaml` renders `deployment.yaml` and `service.yaml`; `secrets/kustomization.yaml` renders the SecretStore and ExternalSecret. The separate `k8s/` directory is not the Argo CD source.
- The app workflow updates `base/deployment.yaml`. Check actual Git and cluster state before assuming an image is deployed.
- Argo CD and External Secrets Operator were installed manually with Helm. Their installations are not yet reliably recreated from declarative platform configuration.
- `secrets/secretstore.yaml` defines `external-secrets.io/v1` SecretStore `aws-secrets`, region `eu-central-1`, referencing Kubernetes Secret `aws-creds`. The correct v1 fields are `accessKeyIDSecretRef` and `secretAccessKeySecretRef`.
- `secrets/externalsecret.yaml` defines ExternalSecret `db-password`, fetching `bank-app/database-password` from AWS Secrets Manager every hour into Kubernetes Secret `db-password`, key `password`.
- The deployment exposes that key as `DB_PASSWORD`. Environment variables in existing pods do not update automatically when a Kubernetes Secret changes: a rollout/restart is needed.
- The ESO manifests are included in the Argo CD overlay. They require ESO CRDs and AWS identity to be present; ESO installation and the referenced credentials remain manual and are not recreated by the overlay.

For project-wide status, risks and remaining work consult the user-level `bank-homelab-overview`, `bank-homelab-delivery` and `bank-homelab-operations` skills.

## Operational guardrails

- Inspect the relevant manifests, Git status and Argo CD source path before edits. Preserve image updates and unrelated local changes.
- Verify rendered resources with `kubectl kustomize overlays/dev`, application sync and deployment rollout. Never dump a Kubernetes Secret or log its value; base64 is not encryption.
- `Ready` on a SecretStore alone does not prove a specific secret is retrievable; check the ExternalSecret and workload separately.
- If infrastructure is destroyed, manual Helm installations and Kubernetes resources disappear; ECR images and application bucket data can also be deleted. Review retention and cost before teardown.
- Update this skill for repository-specific changes and the appropriate user-level homelab skill for cross-repository changes.
