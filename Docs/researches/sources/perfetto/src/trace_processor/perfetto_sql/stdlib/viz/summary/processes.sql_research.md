# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/processes.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/processes.sql`
- Purpose: process-level activity summary. Symbols: `_process_track_summary`, heap profile summaries, `_thread_process_grouped_summary`, `_process_available_info_summary`; deps on `viz.summary.slices`, `viz.summary.threads`, plus profiling/heap tables. Integration: one-stop per-process availability/count summary for UI. Risks: extensive `coalesce`/subquery usage hides missing-data distinctions; only visible metrics are included.
