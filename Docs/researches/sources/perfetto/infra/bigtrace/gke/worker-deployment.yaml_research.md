# Research: sources/perfetto/infra/bigtrace/gke/worker-deployment.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/gke/worker-deployment.yaml`
Purpose: GKE deployment for Bigtrace workers.

- Replica count is `5`.
- Exposes container port `5052`.
- Uses placeholder image and requests CPU `7`.
- Integration role: worker pool discovered by the orchestrator through the service below.
- Risk/study note: no limits, no readiness/liveness probes, and no image value are present in the shown manifest.
