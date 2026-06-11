# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_auto_multiuser.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_auto_multiuser.sql`
Purpose: outputs an Android Automotive multiuser metric with switch timing and previous-user resource usage.

Important symbols/configuration: includes `android.auto.multiuser` and `time.conversion`; constructs repeated `EventData` with nested `UserData`, converting durations to ms.

Dependencies/integration: depends on module table `android_auto_multiuser_timing_with_previous_user_resource_usage`.

Risks: assumes module exposes all required columns; resource numbers are passed through without local sanity checks.

Study notes: demonstrates nested proto construction with module-derived rows.
