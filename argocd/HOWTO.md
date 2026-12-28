# HOWTO

## Add an application

1. Create `argocd/apps/dev/<app>.yaml` with an `Application` whose `project` is an
   AppProject that already exists in `argocd/appprojects/`.
2. Open a pull request. CI runs yamllint and kubeconform.
3. Merge. `root-apps-dev` picks the file up within about three minutes.

Every Application must set `syncPolicy.automated.allowEmpty: false`. Without it, a
source that renders to nothing combined with `prune: true` deletes everything the
Application owns.

## Change Argo CD's own configuration

Edit `argocd/install/argocd/argocd-cm.yaml` or `argocd-rbac-cm.yaml` and merge.
Do not edit these ConfigMaps with `kubectl`: `selfHeal` reverts the change within
minutes.

The same keys must not be set in the Helm values. If a `helm upgrade` writes a key
this repository also owns, the two fight on every reconcile.

## Add a team

Add `argocd/appprojects/<team>.yaml`. Omit `metadata.namespace` - the root
Application supplies it. Keep the `argocd.argoproj.io/sync-wave: "-10"`
annotation, or Applications referencing the project are rejected on first sync
because the project does not exist yet.
