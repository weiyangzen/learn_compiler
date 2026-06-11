# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_multiuser.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_multiuser.sql`
Purpose: wraps templated multiuser event-population logic into a specific “user switch” metric.

Important symbols/configuration: runs `android/android_multiuser_populator.sql` with `output_table_name = event_user_switch`, `start_event = user_start`, `end_event = launcher_end`; final output selects the populated proto row.

Dependencies/integration: thin wrapper over the populator script.

Risks: semantics depend entirely on template parameters and the populator’s event-detection logic.

Study notes: nice example of templated SQL reuse for a concrete metric.
