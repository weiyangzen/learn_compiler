# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_anr.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_anr.sql`
Purpose: serializes ANR rows from `android_anrs` into `AndroidAnrMetric`.

Important symbols/configuration: includes `android.anrs`; output contains repeated ANR entries with process, pid, subject, error id, and timestamp.

Dependencies/integration: entirely depends on upstream module populating `android_anrs`.

Risks: no aggregation or filtering; completeness and schema stability come from the imported module.

Study notes: thin wrapper metric.
