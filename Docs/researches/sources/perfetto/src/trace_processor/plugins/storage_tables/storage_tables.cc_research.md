# Research: sources/perfetto/src/trace_processor/plugins/storage_tables/storage_tables.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/storage_tables/storage_tables.cc`
Purpose: registers essentially all `TraceStorage` dataframes as plugin-visible SQL tables and supplies global timestamp bounds. Important symbols: `AddDataframe`, `InsertIntoBuildFlagsTable`, `InsertIntoModulesTable`, `StorageTablesPlugin::RegisterDataframes`, `GetBoundsMutationCount`, and `GetTimestampBounds`. Dependencies include many generated `*_tables_py.h` headers, `TraceStorage`, build flags, `PluginDataframe`, and `StringPool`. Integration role: this is the main bridge from in-memory storage to the SQL engine, including explicit secondary indexes for hot joins (`v8_js_code.jit_code_id`, `sched_slice.utid`, `slice.parent_id/track_id`, `flow.slice_in/slice_out`). Risks: very manual table list can drift from `TraceStorage`; the comment warns bounds mutation/table enumeration must match in two methods; bounds default to `{INT64_MAX, 0}` if no timestamped rows exist; build-flag/modules inserts assume one-time registration per connection. Study notes: feature tables are conditionally populated from build flags, and some performance behavior depends on manually declared indexes.
