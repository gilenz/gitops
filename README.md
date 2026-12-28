# gitops

Desired state for the private `gke-dev` cluster. Argo CD watches this repository
and makes the cluster match it. Change the cluster by changing this repository,
not with `kubectl`.

Terraform for the cluster itself is in <https://github.com/gilenz/gke>.

## Layout

```
argocd/
  root-appprojects-argocd.yaml   applied by hand, once
  root-install-argocd.yaml       applied by hand, once
  root-apps-dev.yaml             applied by hand, once
  appprojects/                   one file per team
  apps/dev/                      one file per application
  install/argocd/                Argo CD's own ConfigMaps
  HOWTO.md

charts/                          Helm charts maintained here
```

The three `root-*` files are the only things ever applied with `kubectl`.
Each one points Argo CD at a directory, and that directory's contents are then
managed from Git:

```
  root-appprojects-argocd.yaml ──> argocd/appprojects/   ──> AppProjects
  root-install-argocd.yaml     ──> argocd/install/argocd/──> argocd-cm, rbac-cm
  root-apps-dev.yaml           ──> argocd/apps/dev/      ──> Applications
```

Apply them in that order. `root-apps-dev` creates Applications whose `project:`
must already exist, and projects come from `root-appprojects-argocd`.

Push before applying. These run with `prune: true`, so one pointed at a path
that does not exist yet deletes what it was meant to manage.

## Day-to-day

**Add an application:** add one file to `argocd/apps/dev/`. Nothing to apply.

**Change Argo CD's config:** edit `argocd/install/argocd/`.

Both are: commit, push, wait. Argo CD polls roughly every three minutes. There
is no webhook, because nothing outside the VPC can reach this cluster.

See `argocd/HOWTO.md` for the rules that are easy to get wrong.

## Access

```bash
gcloud container fleet memberships get-credentials gke-dev
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Then <https://localhost:8080>, user `admin`. There is no ingress and no load
balancer, so port-forward is the only way in. The certificate warning is
expected.
