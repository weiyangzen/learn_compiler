# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/counters.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/counters.sql`
Purpose: expose perf-sample-attached counters.

Important symbols/configuration: `linux_perf_counter_for_sample(sample_id, counter_name)` delegates directly to intrinsic `__intrinsic_perf_counter_for_sample`; `linux_perf_sample_with_counters` denormalizes `perf_sample` through intrinsic counter-set tables into one row per sample-counter pair.

Dependencies: perf intrinsics, `counter`.

Integration role: convenient access path for correlated perf sampling and hardware/software counters.

Risks/study notes: denormalized view can explode row count on large traces; delegate function hides implementation details but also limits visible SQL-side validation.
