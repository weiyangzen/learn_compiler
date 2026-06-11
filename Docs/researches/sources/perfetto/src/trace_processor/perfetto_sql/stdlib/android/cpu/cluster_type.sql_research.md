# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cpu/cluster_type.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cpu/cluster_type.sql`
Purpose: labels CPUs as little/medium/big from precomputed `cpu.cluster_id` and exposes active-core counts by cluster type. Important symbols: lookup table `_cores`, public `android_cpu_cluster_mapping`, function `_active_cpu_count_for_cluster_type`. Deps: `intervals.overlap`, `cpu`, `sched`, `thread`; integration role is a simple topology abstraction reused by performance/power queries. Risks/study notes: only 2/3/4-cluster devices are encoded, meaning other topologies fall through to NULL cluster types.
