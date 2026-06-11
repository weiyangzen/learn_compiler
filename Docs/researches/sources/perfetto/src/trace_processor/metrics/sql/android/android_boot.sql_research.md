# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_boot.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_boot.sql`
Purpose: large boot metric combining process-state durations, launcher startup, process starts, garbage collection, oom adjuster transitions/durations, and broadcast stats, mostly split by pre/post first user unlock.

Important symbols/configuration: helper functions `get_durations(process_name)` and `first_user_unlocked()`; many views for oom-adjuster transitions and bucket aggregations; output `AndroidBootMetric` has many nested sections.

Dependencies/integration: imports app process starts, broadcasts, garbage collection, oom adjuster, and process metadata modules; also directly reads `slice`, `thread`, `thread_state`, and module tables.

Risks: repeated inline `first_user_unlocked` subqueries create duplication; many aggregates depend on presence of unlock marker slice names and exact process-name strings; metric is broad and therefore schema-sensitive.

Study notes: central Android system-health metric; good place to study how multiple modules are stitched into a single proto.
