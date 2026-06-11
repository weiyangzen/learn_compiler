# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_anomaly.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_anomaly.sql`
Purpose: computes Binder throughput anomaly summaries per process.

Important symbols/configuration: includes `android.binder`; builds per-second rolling counts with window functions over `android_binder_txns`; outputs incoming/outgoing max count per second as repeated process anomalies.

Dependencies/integration: relies on module-provided `android_binder_txns` schema and metric proto constructors.

Risks: uses 1-second range windows on timestamps; meaning depends on clock density and ordering in source table.

Study notes: good example of anomaly extraction from transactional modules via SQL windowing.
