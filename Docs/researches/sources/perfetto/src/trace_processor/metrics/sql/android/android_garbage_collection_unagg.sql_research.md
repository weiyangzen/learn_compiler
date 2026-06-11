# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_garbage_collection_unagg.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_garbage_collection_unagg.sql`
Purpose: outputs one proto row per GC event with attached process metadata.

Important symbols/configuration: includes GC and suspend modules; computes rates such as `reclaimed_mb/(gc_running_dur/1e6)` and monotonic duration excluding suspend; adds `gc_count = 1`.

Dependencies/integration: depends on `android_garbage_collection_events`, `_extract_duration_without_suspend`, and `process_metadata`.

Risks: divide-by-zero behavior depends on SQLite semantics if durations are zero; left join on metadata means missing process metadata is allowed.

Study notes: event-level counterpart to the aggregated GC stats metric.
