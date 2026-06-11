# Research: sources/perfetto/src/trace_processor/plugins/sql_stats_table/sql_stats_table.h

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/sql_stats_table/sql_stats_table.h`
Declares the `SqlStatsModule` eponymous-only virtual table, its `Vtab`/`Cursor`, and column enum. Integration role: module API surface and static `kModule` generation. Study note: `Context` is just `TraceStorage`, which keeps the module lightweight.
