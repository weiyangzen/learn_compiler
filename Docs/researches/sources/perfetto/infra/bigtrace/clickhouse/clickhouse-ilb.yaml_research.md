# Research: sources/perfetto/infra/bigtrace/clickhouse/clickhouse-ilb.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-ilb.yaml`
Purpose: internal load balancer service for ClickHouse.

- GKE annotation `networking.gke.io/load-balancer-type: "Internal"` requests an internal LB.
- Exposes service port `80` to target container port `9000`.
- Selects pods labeled `app: clickhouse`.
- Integration role: provides cluster-internal TCP access to ClickHouse’s native port.
- Risk/study note: external port `80` masking backend `9000` is convenient but non-obvious for operators and clients.
