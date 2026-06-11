# Research: sources/perfetto/infra/bigtrace/minikube/worker-service.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/minikube/worker-service.yaml`
Purpose: headless service for worker discovery in Minikube.

- `clusterIP: None`, TCP port `5052`, selector `app: worker`.
- Integration role: enables direct pod discovery for orchestrator-to-worker communication.
- Study note: this mirrors the GKE headless-service pattern.
