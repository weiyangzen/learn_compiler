# Research: sources/perfetto/infra/bigtrace/clickhouse/clickhouse-config.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-config.yaml`
Purpose: Kubernetes `ConfigMap` injecting ClickHouse server configuration.

- Provides `config.xml` with `listen_host=0.0.0.0`, data path `/data/clickhouse`, local user directory under `/data/`, and `user_scripts_path=/var/lib/perfetto-clickhouse`.
- Integration role: mounted by the ClickHouse deployment as a config fragment.
- Risk/study note: the config is minimal and assumes writable mounts at `/data` and `/var/lib/perfetto-clickhouse`; no auth, storage policy, or replication settings are visible here.
