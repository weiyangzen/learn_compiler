# Research: sources/perfetto/infra/bigtrace/minikube/orchestrator-deployment.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/minikube/orchestrator-deployment.yaml`
Purpose: Minikube deployment for the orchestrator.

- Uses local image `docker.io/library/orchestrator_image:latest` with `imagePullPolicy: Never`.
- Single replica, label `app: orchestrator-deployment`, container port `5051`.
- Integration role: local-cluster equivalent of the GKE orchestrator.
- Risk/study note: unlike the GKE manifest, no explicit command/args are shown, so runtime behavior must come from the image entrypoint.
