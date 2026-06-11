# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_multiuser_populator.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_multiuser_populator.sql`
Purpose: templated helper that detects multiuser event bounds, computes duration, joins scheduler activity with CPU frequency, derives top CPU consumers, and emits an `AndroidMultiuserMetric_EventData` proto.

Important symbols/configuration: template variables `{{start_event}}`, `{{end_event}}`, `{{output_table_name}}`; `multiuser_events`, `multiuser_timing`, `sp_sched`, `sp_frequency`, `sched_with_frequency`, `cpu_usage_all`, `cpu_usage`; top 25 CPU consumers retained.

Dependencies/integration: includes `android.startup.startups`; uses `slice`, `sched`, `counter`, `cpu_counter_track`, `thread`, and `process`.

Risks: event detection is heuristic and slice-name based; launcher end selection can return multiple startup rows; CPU calculation uses `SUM(dur * freq_khz) / 1e9` as kcycles and depends on span-join fidelity.

Study notes: important helper script for multiuser analyses; illustrates templated event-bound computation plus CPU attribution.
