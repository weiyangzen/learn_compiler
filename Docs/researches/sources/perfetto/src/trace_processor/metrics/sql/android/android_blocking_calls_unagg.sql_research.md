# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_blocking_calls_unagg.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_blocking_calls_unagg.sql`
Purpose: reports per-process unaggregated blocking-call summaries outside CUJ context.

Important symbols/configuration: builds `process_info`, `android_blocking_calls_unagg_calls`, and `filtered_processes_with_non_zero_blocking_calls`; output nests blocking-call aggregates under process metadata.

Dependencies/integration: depends on `android/process_metadata.sql`, `_android_critical_blocking_calls`, and process tables.

Risks: `filtered_processes_with_non_zero_blocking_calls` is created twice identically, suggesting copy-paste drift; uses plain `CREATE TABLE` instead of `CREATE PERFETTO TABLE` in places, which may reflect older style or intended temp-table semantics.

Study notes: simpler process-centric view of the critical blocking-call dataset.
