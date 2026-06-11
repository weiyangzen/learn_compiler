# Research: sources/perfetto/src/trace_processor/plugins/interval_intersect/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/interval_intersect/BUILD.gn`
Build file for interval intersection plugin. Links interval/container utilities, dataframe support, Perfetto SQL intrinsic partitioned-interval types, SQLite, storage, and types. Integration role: packages an n-way interval overlap operator for SQL. Study note: explicit dependency on interval tree/intersector containers matches the core algorithm in `.cc`.
