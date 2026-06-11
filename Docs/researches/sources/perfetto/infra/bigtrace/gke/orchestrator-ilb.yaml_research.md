# Research: sources/perfetto/infra/bigtrace/gke/orchestrator-ilb.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/gke/orchestrator-ilb.yaml`
Purpose: internal load balancer service for the orchestrator.

- Internal GKE load balancer, service port `80` to target `5051`.
- Selects `app: orchestrator`.
- Integration role: entrypoint to the orchestrator from inside the VPC.
- Risk/study note: same port-remapping caveat as the ClickHouse ILB.
