# bootstrap

The only files in this repository applied by hand. Everything else arrives
through Argo CD.

Apply once, in numeric order, after the repository has been pushed:

```bash
kubectl apply -f argocd/bootstrap/01-root-appprojects.yaml
# wait for it to go Synced, then:
kubectl apply -f argocd/bootstrap/02-root-install.yaml \
              -f argocd/bootstrap/03-root-apps-dev.yaml
```

Order is not cosmetic. `03` creates Applications whose `project:` must already
exist, and projects come from `01`. Applying them together works only if `01`
happens to sync first.

Push before applying. These Applications run with `prune: true`, so one pointed
at a path that does not exist yet will delete what it was meant to manage.

## What each one does

| File | Watches | Result |
| --- | --- | --- |
| `01-root-appprojects.yaml` | `argocd/appprojects/` | creates every AppProject |
| `02-root-install.yaml` | `argocd/install/argocd/` | Argo CD starts managing its own config |
| `03-root-apps-dev.yaml` | `argocd/apps/dev/` | creates every Application in dev |

After `02` syncs, stop editing `argocd-cm` and `argocd-rbac-cm` with kubectl -
`selfHeal` reverts any such change within minutes.

These three are never re-applied. To change what they point at, edit the file
and apply it again deliberately.
