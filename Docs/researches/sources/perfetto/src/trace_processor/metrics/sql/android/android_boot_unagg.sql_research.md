# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_boot_unagg.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_boot_unagg.sql`
Purpose: unaggregated boot companion metric with per-process-start rows and post-unlock GC event rows.

Important symbols/configuration: imports process starts, garbage collection, suspend; output nests all apps, broadcast starts, service starts, and GC events with monotonic duration excluding suspend.

Dependencies/integration: depends on `android_app_process_starts`, `android_garbage_collection_events`, `_extract_duration_without_suspend`, and unlock marker slices.

Risks: unlock-timestamp logic is duplicated inline several times; zero/absent unlock marker falls back to `0`, broadening results to the full trace.

Study notes: useful when debugging the aggregate boot metric.
