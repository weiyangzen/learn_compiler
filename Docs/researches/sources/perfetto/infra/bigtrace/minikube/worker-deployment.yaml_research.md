# Research: sources/perfetto/infra/bigtrace/minikube/worker-deployment.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/minikube/worker-deployment.yaml`
Purpose: Minikube deployment for workers.

- Three replicas, local image `docker.io/library/worker_image:latest`, `imagePullPolicy: Never`, container port `5052`.
- Integration role: local worker pool corresponding to the headless service below.
- Risk/study note: no resource settings or probes are declared.
