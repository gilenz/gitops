# gitops

Desired state for the `gke-dev` cluster. Argo CD watches this repository and makes
the cluster match it. Change the cluster by changing this repository, not with
`kubectl`.

## Layout

```
argocd/
  root-install-argocd.yaml       Argo CD's own ConfigMaps
  root-appprojects-argocd.yaml   every AppProject
  root-apps-dev.yaml             every Application in dev
  install/argocd/                argocd-cm, argocd-rbac-cm
  appprojects/                   one file per team
  apps/dev/                      one file per application
```

The three `root-*` Applications are applied once by hand at bootstrap. Everything
after that is a commit.

## Adding an application

Add one file to `argocd/apps/dev/`. `root-apps-dev` recurses that directory, so
there is no index to update.

See `argocd/HOWTO.md`.

## Cluster

Private GKE cluster, no public control plane endpoint and no ingress. Access is
through the GKE Connect gateway:

```bash
gcloud container fleet memberships get-credentials gke-dev
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Then <https://localhost:8080>. There is no webhook from GitHub, because nothing
outside the VPC can reach the cluster, so Argo CD polls this repository roughly
every three minutes.

Terraform for the cluster itself lives in <https://github.com/gilenz/gke>.
