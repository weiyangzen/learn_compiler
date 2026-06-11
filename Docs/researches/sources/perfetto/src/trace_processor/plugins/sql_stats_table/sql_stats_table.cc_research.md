# Research: sources/perfetto/src/trace_processor/plugins/sql_stats_table/sql_stats_table.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/sql_stats_table/sql_stats_table.cc`
Implements eponymous virtual table `sqlstats` exposing `query`, `started`, `first_next`, and `ended` from `TraceStorage::sql_stats()`. The module is simple: `Connect` declares schema, `Filter` resets row counters, `Column` indexes into parallel vectors in `SqlStats`, and `Rowid` is unsupported. Dependencies are plugin registration, SQLite result helpers, and `TraceStorage`. Integration role: debugging/introspection tool for SQL engine performance. Risks/study notes: no filtering or indexing support, so scans always traverse all recorded entries.
