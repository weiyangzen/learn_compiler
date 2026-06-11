# Research: sources/perfetto/infra/bigtrace/clickhouse/clickhouse-deployment.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-deployment.yaml`
Purpose: single-replica Kubernetes deployment for ClickHouse in Bigtrace infra.

- Mounts the config `ConfigMap` and a PVC named `clickhouse`.
- Exposes ports `8123` and `9000`.
- Sets `BIGTRACE_ORCHESTRATOR_ADDRESS` env var, but the value is left as a placeholder comment.
- Requests/limits are `300m/600m` CPU and `2Gi/4Gi` memory.
- Integration role: runtime for ClickHouse storage/query service, backed by the YAML config above.
- Risks/study notes: image and orchestrator address are intentionally unset placeholders; deployment is not runnable until templated; only one replica implies no HA.
