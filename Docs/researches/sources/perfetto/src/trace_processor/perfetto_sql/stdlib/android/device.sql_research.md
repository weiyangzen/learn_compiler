# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/device.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/device.sql`
Purpose: derives device codename/model-ish string from `machine.android_build_fingerprint`. Important symbols: table `android_device_name` and staged substring CTEs. Deps: `machine` table only. Integration role: lightweight metadata normalization. Risks/study notes: parsing assumes fingerprint shape with slashes and colon exactly as documented in the comment.
