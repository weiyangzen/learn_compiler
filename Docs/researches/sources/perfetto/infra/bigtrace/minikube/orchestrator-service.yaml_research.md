# Research: sources/perfetto/infra/bigtrace/minikube/orchestrator-service.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/minikube/orchestrator-service.yaml`
Purpose: Minikube `NodePort` service for orchestrator access.

- Exposes `5051` internally and `30051` as the node port.
- Selects `app: orchestrator-deployment`.
- Integration role: simple external access path in Minikube.
- Study note: label key differs from GKE (`orchestrator-deployment` vs `orchestrator`), so manifests are environment-specific rather than shared.
