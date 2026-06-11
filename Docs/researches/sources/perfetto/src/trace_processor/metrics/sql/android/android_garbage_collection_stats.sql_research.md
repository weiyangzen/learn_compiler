# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_garbage_collection_stats.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_garbage_collection_stats.sql`
Purpose: emits aggregate garbage collection statistics plus per-process stats.

Important symbols/configuration: runs `process_metadata.sql`, includes `android.garbage_collection`; output pulls from `_android_garbage_collection_stats` and `_android_garbage_collection_process_stats`.

Dependencies/integration: thin serializer over module-generated stats tables.

Risks: assumes module tables have singleton/global row semantics for the top-level select.

Study notes: primarily a packaging layer.
