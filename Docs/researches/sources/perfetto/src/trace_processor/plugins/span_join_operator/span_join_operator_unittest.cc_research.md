# Research: sources/perfetto/src/trace_processor/plugins/span_join_operator/span_join_operator_unittest.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/span_join_operator/span_join_operator_unittest.cc`
Direct virtual-table tests over an in-memory `PerfettoSqlConnection`. Coverage includes normal partitioned joins, null partition keys, mixed/no partitioning, left join semantics, uppercase module name handling, one-sided missing `dur`, and rejection when both inputs lack `dur`. Dependencies are the operator module, SQLite C API, connection/scoped statement helpers, string pool, and gTest. Integration role: executable spec for observable SQL behavior. Study notes: tests focus on row outputs, not constraint pushdown or `source_geq` internals.
