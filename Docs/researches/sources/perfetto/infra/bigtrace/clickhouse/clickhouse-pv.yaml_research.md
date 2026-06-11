# Research: sources/perfetto/infra/bigtrace/clickhouse/clickhouse-pv.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-pv.yaml`
Purpose: static `PersistentVolume` definition for ClickHouse data.

- Declares `6Gi` capacity, `ReadWriteOnce`, storage class `standard-rwo`, `hostPath: /mnt/clickhouse`, reclaim policy `Retain`.
- Integration role: backing volume for the ClickHouse PVC/Deployment.
- Risk/study note: `hostPath` ties storage to a specific node and is not portable/managed like cloud disks; capacity here conflicts with the PVC request below.
