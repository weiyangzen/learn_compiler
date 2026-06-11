# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_mem.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_mem.sql`
Purpose: aggregates per-process memory statistics across several counter families and priority buckets into `AndroidMemoryMetric`.

Important symbols/configuration: runs `process_mem.sql`, `span_view_stats.sql`, and `mem_stats_priority_breakdown.sql` for several table names; builds `mem_all_processes`, `mem_all_process_priorities`, `process_priority_view`, and `process_metrics_view`.

Dependencies/integration: relies on generated `*_stats_proto` and `*_by_priority_stats_proto` views from helper SQL scripts.

Risks: wide fan-out of helper-generated view names makes refactors brittle; absence of outer joins in SQLite is worked around via union-derived driving tables.

Study notes: classic orchestration metric assembling several reusable memory-stat helpers.
