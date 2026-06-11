# Research: sources/perfetto/src/trace_processor/plugins/sql_stats_table/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/sql_stats_table/BUILD.gn`
Build file for SQL stats virtual table plugin. Links base/plugin infra, SQL engine, SQLite, storage, and types. Integration role: exposes trace-processor internal SQL timing stats as a table. Study note: minimal dependency set reflects a read-only storage-backed module.
