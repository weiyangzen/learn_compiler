# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/export/to_firefox_profile.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/export/to_firefox_profile.sql`
Purpose: exports Perfetto trace/profile data to Firefox Profiler JSON schema.

Important symbols/configuration: a family of helper functions build JSON tables (`_export_firefox_*`). `_export_to_firefox_table` materializes denormalized stack/frame/function/string indices from `perf_sample`, `stack_profile_callsite`, `stack_profile_frame`, and inline symbols. Thread export composes samples, stackTable, frameTable, stringArray, funcTable, and empty marker/resource/native-symbol tables. `export_to_firefox_profile()` builds the top-level profile JSON.

Dependencies: heavy use of JSON SQL functions, `perf_sample`, stack-profile tables, `thread`, `process`, and a materialized intermediate table for performance.

Integration role: bridges Perfetto sampling data into Firefox’s profiler ecosystem.

Risks/study notes: assumes sampling-only profile features; many Firefox schema fields are stubbed/empty; threads are exported for every `thread` row, even those without samples, unless filtered elsewhere by joins; comments note performance sensitivity around stack-table lookups.
