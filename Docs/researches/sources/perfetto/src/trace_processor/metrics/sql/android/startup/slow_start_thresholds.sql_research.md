# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/slow_start_thresholds.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/slow_start_thresholds.sql`
- Purpose: centralizes numeric thresholds for slow-start heuristics and exposes them as scalar functions.
- Important symbols: `slow_start_thresholds` view with fixed constants; `threshold_*()` accessors for runnable percentage, blocking I/O, JIT activity, broadcast counts, etc.
- Dependencies/integration: imported by slow-start analysis so thresholds can be referenced symbolically from SQL instead of inlining constants everywhere.
- Risks/study notes: all thresholds are hard-coded in one-row SQL, so tuning requires source edits; no device/app-specific adaptation is visible.
