# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_io.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_io.sql`
Purpose: aggregates F2FS counter stats and write stats into `AndroidIo`.

Important symbols/configuration: includes `android.io`; output serializes `_android_io_f2fs_counter_stats` and `_android_io_f2fs_aggregate_write_stats`.

Dependencies/integration: wrapper around imported module tables.

Risks: metric content is limited to what the module provides; no local postprocessing.

Study notes: simple aggregation wrapper.
