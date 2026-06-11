# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/cpu_time.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/cpu_time.sql`
- Purpose: compute CPU runtime and CPU cycles per thread slice. Symbols: `thread_slice_cpu_time` intersects `thread_slice` with `sched`; `thread_slice_cpu_cycles` exposes `cpu_cycles_per_thread_slice` from `linux.cpu.utilization.slice`. Integration: slice-level performance accounting. Risks: requires scheduling/frequency data; slices with partial frequency coverage can yield null cycles.
