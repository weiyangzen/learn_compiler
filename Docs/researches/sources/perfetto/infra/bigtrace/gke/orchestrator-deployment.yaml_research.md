# Research: sources/perfetto/infra/bigtrace/gke/orchestrator-deployment.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/gke/orchestrator-deployment.yaml`
Purpose: GKE deployment for the Bigtrace orchestrator.

- Runs `/perfetto/out/dist/orchestrator_main` with args `-l worker:5052 -r dns:/// -s 0.0.0.0:5051 -t 100`.
- Image field is a placeholder for Artifact Registry.
- Requests and limits both pin CPU to `7`.
- Integration role: central coordinator targeting the headless `worker` service via DNS.
- Risk/study note: image must be templated before use; high fixed CPU reservation may constrain scheduling.
