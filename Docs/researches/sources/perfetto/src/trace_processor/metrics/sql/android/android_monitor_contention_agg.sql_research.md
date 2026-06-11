# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_monitor_contention_agg.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_monitor_contention_agg.sql`
Purpose: process-level aggregation of total and main-thread monitor contention counts and durations.

Important symbols/configuration: includes `android.monitor_contention`; computes `full_contention`, `main_thread_contention`, `amc_process_agg`; final output is repeated `ProcessAggregation`.

Dependencies/integration: based on `android_monitor_contention` module table.

Risks: left join means processes with no main-thread contention get nulls unless consumer treats them as zero.

Study notes: summary companion to the detailed contention metric.
