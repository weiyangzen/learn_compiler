# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_monitor_contention.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_monitor_contention.sql`
Purpose: serializes detailed monitor-contention chains, including nested thread-state and blocked-function breakdowns.

Important symbols/configuration: includes `android.monitor_contention`; output iterates `android_monitor_contention_chain` and nests related breakdown tables by `id`.

Dependencies/integration: wholly driven by the imported contention module.

Risks: large nested output size for traces with many contention chains; semantic correctness depends on module-generated chain IDs and joins.

Study notes: detailed forensic metric, not a summary metric.
