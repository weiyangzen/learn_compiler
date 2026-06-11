# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/slice.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/slice.sql`
Purpose: attribute CPU cycle estimates to thread slices.

Important symbols/configuration: `cpu_cycles_per_thread_slice` intersects `thread_slice` with `_cpu_freq_per_thread` partitioned by `utid`, aggregates cycles, and only keeps rows where summed intersection duration equals original slice duration. Interval-limited variant first cuts `thread_slice` to the query window with `_interval_intersect_single!`.

Dependencies: `linux.cpu.utilization.general`, `intervals.intersect`, `slices.with_context`, `thread_slice`.

Integration role: bridges scheduling/frequency metrics back to user-visible slices.

Risks/study notes: equality join on full duration means slices with partial missing frequency coverage yield null metrics; only `dur > 0` and `utid > 0` slices participate.
