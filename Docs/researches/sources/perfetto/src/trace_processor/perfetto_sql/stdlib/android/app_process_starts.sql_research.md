# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/app_process_starts.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/app_process_starts.sql`
Purpose: reconstructs app cold starts across activity/service/broadcast/provider flows and correlates them with `system_server` process-start dispatch. Important symbols: `_proc_start`, `_cold_start`, `_cold_proc_start`, `_provider_start`, `_provider_proc_start`, final `android_app_process_starts` table. Deps: `slices.with_context`, core slice/process tables, string parsing helpers. Integration role: provides canonical cold-start timing breakdowns for Android startup analysis. Risks/study notes: heavily dependent on slice naming conventions (`Start proc:*`, `bindApplication`, `performCreate:*`, etc.), uses `GROUP BY cold_start.upid` with `max(proc_start.ts)` which may be ambiguous across repeated starts, and provider detection is defined by exclusion from other starts.
