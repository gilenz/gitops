# gitops

Desired state for the private `gke-dev` cluster. Argo CD watches this repository
and makes the cluster match it. Change the cluster by changing this repository,
not with `kubectl`.

Terraform for the cluster, and for the Argo CD install itself, is in
<https://github.com/gilenz/gke>.

## Layout

```
argocd/
  appprojects/      one file per team
  apps/dev/         one file per application
  install/argocd/   Argo CD's own ConfigMaps
  HOWTO.md

charts/             Helm charts maintained here
```

## Who owns what

Nothing in this repository is applied by hand.

| Owner | What |
| --- | --- |
| Terraform (`gilenz/gke`) | the cluster, the Argo CD Helm release, and the three root Applications that point at the directories below |
| This repository | `argocd-cm`, `argocd-rbac-cm`, AppProjects, and every Application |

The root Applications are created by the `argocd-apps` Helm release in
`argocd.tf`. Each points at one directory here:

```
  root-appprojects-argocd ──> argocd/appprojects/    ──> AppProjects
  root-install-argocd     ──> argocd/install/argocd/ ──> argocd-cm, rbac-cm
  root-apps-dev           ──> argocd/apps/dev/       ──> Applications
```

A key set both in the Helm values and here will flip back and forth on every
reconcile, because Argo CD's `selfHeal` and Helm each think they own it. That
is why `values-argocd.yaml` in the Terraform repo sets almost nothing.

## Day-to-day

**Add an application:** add one file to `argocd/apps/dev/`.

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
