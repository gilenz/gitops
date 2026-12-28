# gitops

Desired state for the private `gke-dev` cluster. Argo CD watches this repository
and makes the cluster match it. Change the cluster by changing this repository,
not with `kubectl`.

Terraform for the cluster itself is in <https://github.com/gilenz/gke>.

## Layout

```
argocd/
  bootstrap/      applied by hand, once, in numeric order    <- start here
  install/        Argo CD's own config, managed by 02
  appprojects/    one file per team, managed by 01
  apps/dev/       one file per application, managed by 03

manifests/        plain Kubernetes manifests the Applications deploy
```

Three directories are owned by Argo CD, one is applied by a human. That is the
whole model:

```
  you ──apply once──> argocd/bootstrap/ ──> Argo CD
                                              │ watches
                      ┌───────────────────────┼───────────────────────┐
                      ▼                       ▼                       ▼
              argocd/appprojects/     argocd/install/         argocd/apps/dev/
                      │                       │                       │
                      ▼                       ▼                       ▼
                 AppProjects          argocd-cm, rbac-cm        Applications
                                                                       │
                                                                       ▼
                                                              manifests/demo/
```

## Day-to-day

**Add an application:** add one file to `argocd/apps/dev/`. Nothing to apply, no
index to update.

**Change Argo CD's config:** edit `argocd/install/argocd/`.

**Change a deployed app:** edit under `manifests/`.

All three are: commit, push, wait. Argo CD polls roughly every three minutes.
There is no webhook, because nothing outside the VPC can reach this cluster.

See `argocd/HOWTO.md` for the rules that are easy to get wrong.

## Access

```bash
gcloud container fleet memberships get-credentials gke-dev
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Then <https://localhost:8080>, user `admin`. There is no ingress and no load
balancer, so port-forward is the only way in. The certificate warning is
expected.
