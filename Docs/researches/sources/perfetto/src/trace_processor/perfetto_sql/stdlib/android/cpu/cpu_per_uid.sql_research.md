# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cpu/cpu_per_uid.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cpu/cpu_per_uid.sql`
Purpose: surfaces intrinsic CPU-per-UID tracks and converts cumulative counters into deltas/ratios. Important symbols: `android_cpu_per_uid_track`, `android_cpu_per_uid_counter`, use of `counter_leading_intervals!`. Deps: `counters.intervals`, intrinsic `__intrinsic_android_cpu_per_uid_track`, `package_list`, `counter`. Integration role: normalized CPU accounting by UID and cluster. Risks/study notes: package name choice is arbitrary when multiple packages share a UID, and `cpu_ratio` divides by `dur`, so zero/irregular intervals would be sensitive.
