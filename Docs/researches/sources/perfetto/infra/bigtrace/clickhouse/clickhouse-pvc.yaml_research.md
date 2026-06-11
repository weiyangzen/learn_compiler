# Research: sources/perfetto/infra/bigtrace/clickhouse/clickhouse-pvc.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-pvc.yaml`
Purpose: `PersistentVolumeClaim` for ClickHouse storage.

- Requests `ReadWriteOnce` and `64Gi` of storage.
- Integration role: claim consumed by the ClickHouse deployment.
- Risk/study note: this does not specify a storage class and requests `64Gi`, which does not match the provided `6Gi` PV; with only the shown manifests, binding would fail unless another suitable PV/storage class exists.
