# charts

Helm charts maintained in this repository, for applications that do not ship
their own.

Currently empty. `bringits` is deployed from the chart in its own repository
(`gilenz/bringits`, path `charts/app`), so there is nothing to vendor here yet.

Add a chart here only when the application has no chart of its own, or when
the chart must be versioned alongside cluster state rather than alongside the
application code.
