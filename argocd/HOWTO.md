# HOWTO

## Add an application

1. Create `argocd/apps/dev/<app>.yaml` with an `Application` whose `project` is an
   AppProject that already exists in `argocd/appprojects/`.
2. Open a pull request. CI runs yamllint and kubeconform.
3. Merge. `root-apps-dev` picks the file up within about three minutes.

Every Application must set `syncPolicy.automated.allowEmpty: false`. Without it, a
source that renders to nothing combined with `prune: true` deletes everything the
Application owns.

Every Application must also carry:

```yaml
metadata:
  finalizers:
    - resources-finalizer.argocd.argoproj.io
```

Deleting an Application does **not** delete what it deployed. Without the
finalizer, removing the file from `argocd/apps/dev/` makes `root-apps-dev`
prune the Application while its Deployments, Services and pods keep running
with nothing managing them. They do not show up in the Argo CD UI afterwards,
because the Application that owned them is gone.

## Remove an application

Delete its file from `argocd/apps/dev/` and merge. Then confirm the workloads
actually went:

```bash
kubectl get all -n <its namespace>
```

The namespace itself is left behind. `CreateNamespace=true` creates one but
nothing owns it, so delete it by hand if it is now empty.

## Change Argo CD's own configuration

Edit `argocd/install/argocd/argocd-cm.yaml` or `argocd-rbac-cm.yaml` and merge.
Do not edit these ConfigMaps with `kubectl`: `selfHeal` reverts the change within
minutes.

The same keys must not be set in the Helm values. The Helm release lives in
`gilenz/gke` (`argocd.tf` plus `values-argocd.yaml`); if it writes a key this
repository also owns, the two fight on every reconcile.

## Change the root Applications

They are not in this repository. They are rendered by the `argocd-apps` Helm
release in `gilenz/gke`, file `argocd.tf`. Changing which directory one watches
is a Terraform change, not a commit here.

## Add a team

Add `argocd/appprojects/<team>.yaml`. Omit `metadata.namespace` - the root
Application supplies it. Keep the `argocd.argoproj.io/sync-wave: "-10"`
annotation, or Applications referencing the project are rejected on first sync
because the project does not exist yet.
