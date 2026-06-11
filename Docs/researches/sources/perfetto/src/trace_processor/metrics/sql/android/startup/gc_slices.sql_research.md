# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/gc_slices.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/gc_slices.sql`
- Purpose: derives GC activity during launches, then aggregates running-time GC cost per launch.
- Important symbols: `gc_slices` filters `thread_slices_for_all_launches` by GC slice-name globs; `gc_slices_by_state` is a `SPAN_JOIN` with `thread_state_extended`; `running_gc_slices_materialized` sums `dur` where `state = 'Running'`.
- Dependencies/integration: depends on launch-scoped slice materialization and thread-state breakdown; feeds other startup diagnostics that care about GC during app startup.
- Risks/study notes: GC matching is name-based and incomplete if ART naming changes; `SPAN_JOIN` cost can be high on large traces; only `Running` time is summed, not blocked/waiting GC impact.
