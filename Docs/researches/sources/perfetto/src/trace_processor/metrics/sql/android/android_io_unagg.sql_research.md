# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_io_unagg.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_io_unagg.sql`
Purpose: emits unaggregated F2FS write records.

Important symbols/configuration: includes `android.io`; outputs repeated `AndroidIoUnaggregated_F2fsWriteUnaggreagatedStat` rows from `_android_io_f2fs_write_stats`.

Dependencies/integration: direct module serialization.

Risks: typo in proto type name is likely schema-fixed; should not be “cleaned up” casually.

Study notes: event-level IO metric companion.
