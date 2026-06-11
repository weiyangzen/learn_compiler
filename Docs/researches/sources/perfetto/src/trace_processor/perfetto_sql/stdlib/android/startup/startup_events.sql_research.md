# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startup_events.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startup_events.sql`
Purpose: extracts raw activity-launch slices from `system_server`. Key symbol: `_startup_events`. Integration role: provides the low-level “launching: package” events consumed by older startup detection modules. Risks/study: depends on ATrace/process-slice availability and assumes package name lives after `": "` in the slice name.
