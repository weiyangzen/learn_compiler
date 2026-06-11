# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_mem_unagg.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_mem_unagg.sql`
Purpose: emits unaggregated per-process memory value histories.

Important symbols/configuration: runs `process_mem.sql` plus `process_unagg_mem_view.sql` for anon RSS, swap, file RSS, and anon+swap; builds `process_unagg_metrics_view` and final `AndroidMemoryUnaggregatedMetric`.

Dependencies/integration: depends on helper-generated `*_unagg_values` views and the `process` table.

Risks: only includes processes with non-null names; Java heap is absent here unlike the aggregated memory metric.

Study notes: lower-level complement to `android_mem.sql`.
