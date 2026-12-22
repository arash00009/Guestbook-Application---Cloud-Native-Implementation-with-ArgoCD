# Guestbook on OpenShift with Argo CD

A three-tier guestbook deployed to a shared OpenShift cluster, with GitHub Actions building the images and Argo CD syncing the manifests. School project from my DevOps Engineer programme (January 2026).

**My work:** container images, Kubernetes manifests, CI workflow and Argo CD deployment.
**Not my work:** the application code in `backend/` and `frontend/index.html` comes from the course material by Jonas Björk. I have only made small security changes to it.

## Architecture

```
Browser → Route → frontend (Nginx, 2 replicas)
                      │ /api/*
                      ▼
                  backend (Go, 2 replicas) → PostgreSQL (PVC)
                                           → Redis (cache)
```

| Part | Technology |
|---|---|
| Platform | OpenShift |
| GitOps | Argo CD, watching `k8s/` |
| CI | GitHub Actions: builds both images and pushes them to Quay.io |
| Images | Red Hat UBI, multi-stage build for the backend |

## Repository layout

```
backend/                 Go API and Containerfile
frontend/                Nginx config, page and Containerfile
k8s/arash-backend.yaml   backend, PostgreSQL and Redis: Deployments, Services and PVCs
k8s/arash-frontend.yaml  frontend Deployment, Service and Route
k8s/arash-config.yaml    ConfigMap
examples/                Secret template with placeholders
```

## Deploy

Needs an OpenShift project and the `oc` CLI. The secrets are created by hand and are not in Git:

```bash
oc create secret generic arash-db-password \
  --from-literal=username=guestbook \
  --from-literal=password="$(openssl rand -hex 16)"
oc create secret generic arash-redis-password \
  --from-literal=password="$(openssl rand -hex 16)"

oc apply -f k8s/
oc get route arash-frontend
```

With Argo CD, create an Application that points at this repository with path `k8s`, and turn on automated sync, prune and self-heal.

The PVCs use the storage class `lvms-vg1` from the school cluster. Change it to one that exists in yours.

## Known limitations

- Early versions of this repository had demo passwords committed as base64 Secrets. Base64 is not encryption. They were removed and must not be reused.
- CI builds and pushes but runs no tests.
- The manifests run the `latest` tag, so a new image needs a rollout restart. Pinning the commit SHA would be the next step.
- There are no NetworkPolicies, and PostgreSQL and Redis run as single replicas.

## What was hard

- **Shared cluster:** many students used the same namespace, so every resource has an `arash-` prefix.
- **Registry credentials in CI:** solved with GitHub Secrets and a Quay.io robot account.
