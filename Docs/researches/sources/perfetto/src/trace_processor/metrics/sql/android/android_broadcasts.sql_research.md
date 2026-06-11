# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_broadcasts.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_broadcasts.sql`
Purpose: emits broadcast count and duration aggregations by intent and process.

Important symbols/configuration: includes `android.broadcasts`; output uses `_android_broadcasts_minsdk_u` for count and duration summaries.

Dependencies/integration: thin wrapper over the imported module.

Risks: field labels contain `brodcast` typos, which likely reflect stable proto field names and should not be casually changed.

Study notes: straightforward aggregate metric.
