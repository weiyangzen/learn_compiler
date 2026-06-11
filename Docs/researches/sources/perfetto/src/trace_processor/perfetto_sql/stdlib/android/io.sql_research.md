# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/io.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/io.sql`
Purpose: summarizes Android f2fs counters and write events. Key symbols: `_android_io_f2fs_counter_stats`, `_android_io_f2fs_write_stats`, `_android_io_f2fs_aggregate_write_stats`; inputs are `counter`, `counter_track`, `ftrace_event`, `thread`, and `process`. Integration role: exposes lightweight storage-health and write-attribution rollups for consumers that do not want raw `ftrace_event` access. Risks/study: the TODO explicitly notes dependence on raw tables, and write attribution only sees traces with `f2fs_write_end*` events plus relevant args.
