# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/general.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/general.sql`
Purpose: shared helpers and base joins for CPU utilization and cycle metrics.

Important symbols/configuration: partition helpers `_partition_start/_partition_count/_partitions/_interval_partitions`; `_cpu_avg_utilization_per_period` computes runtime fractions over fixed periods from a sched-like table. `_cpu_freq_for_metrics` filters non-null frequency intervals. `_sched_without_id` drops idle threads and open-ended sched rows. `SPAN_LEFT_JOIN` on `_sched_without_id` and `_cpu_freq_for_metrics` yields `_cpu_freq_per_thread`.

Dependencies: `linux.cpu.frequency`, `sched`, `thread`, `SPAN_LEFT_JOIN`.

Integration role: central substrate for all later per-thread/process/system cycle and utilization tables.

Risks/study notes: `_partitions` seeds row generation from `sched`, so very short/empty sched traces could make partition generation brittle as comment notes; join quality depends on aligned `ucpu` partitions and frequency coverage.
