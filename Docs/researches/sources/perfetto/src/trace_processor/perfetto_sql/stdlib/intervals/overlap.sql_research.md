# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/overlap.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/overlap.sql`
Purpose: overlap counting, overlap checks, hierarchy flattening, and interval merge helpers.

Important symbols/configuration: `intervals_overlap_count`/`intervals_overlap_count_by_group` convert intervals into delta events and cumulative counts; `_intervals_overlap_in_table` detects overlaps by comparing each end to next start; `_intervals_merge_root_and_children*` combine root/child interval hierarchies; `_intervals_flatten` partitions a rooted hierarchy into non-overlapping “active leaf” spans; `interval_merge_overlapping` and `interval_merge_overlapping_partitioned` merge overlapping/adjacent intervals.

Dependencies: includes `intervals.intersect`, `android.monitor_contention`, and metasql unparenthesize.

Integration role: broad interval utility module reused by block I/O and other higher-level analyses.

Risks/study notes: open-ended intervals (`dur = -1`) are specially excluded in several places; flattening assumes children never exceed ancestor duration; partitioned merge depends on correctly ordered `ts` and non-negative durations.
