# Research: sources/perfetto/tools/gen_clickhouse_bigtrace_protos.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/gen_clickhouse_bigtrace_protos.py`
Purpose: analogous codegen script for ClickHouse Bigtrace Python protos. Important behavior mirrors the Bigtrace generator but outputs to `python/perfetto/bigtrace_clickhouse` and rewrites imports with `sed` from `protos.perfetto` to `.`. Dependencies and risks are similar: `python3`, `grpc_tools.protoc`, `sed`, ignored subprocess failures, and brittle post-generation import rewrites. Integration role: packaging glue for a separate Python namespace/layout.
