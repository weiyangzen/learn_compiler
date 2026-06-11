# Research: sources/perfetto/infra/bigtrace/gke/worker-service.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/gke/worker-service.yaml`
Purpose: headless Kubernetes service for worker peer discovery.

- `clusterIP: None` creates DNS entries for individual worker pods.
- Exposes port `5052` and selects `app: worker`.
- Integration role: matches the orchestrator’s `worker:5052` target and `dns:///` resolver usage.
- Study note: this is infrastructure for service discovery rather than load balancing.
