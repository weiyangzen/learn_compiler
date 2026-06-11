# Research: sources/perfetto/src/trace_processor/plugins/storage_tables/BUILD.gn

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/storage_tables/BUILD.gn`
Purpose: builds the `storage_tables` plugin source set. Important config: guarded by `assert(enable_perfetto_trace_processor_sqlite)`, sources are only `storage_tables.cc/.h`, and deps pull in plugin, storage, tables, and types layers. Integration role: ensures the plugin compiles only in SQLite-enabled TP builds. Risk: missing table-related deps will surface as generated-header/linkage failures because the plugin touches many storage tables.
