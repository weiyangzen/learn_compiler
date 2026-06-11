# Research: sources/perfetto/src/trace_processor/metrics/sql/android/p_state.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/p_state.sql`
Combines scheduler/frequency data with `cpuidle` counters to report CPU p-state occupancy over an arbitrary interval. Key objects are `p_state_cpu_idle_counter`, virtual table `p_state_sched_freq_idle`, and function `p_state_over_interval(start_ns, end_ns)`; dependency is `android/android_cpu_agg.sql` for `cpu_freq_sched_per_thread`. Integration role is interval-based CPU frequency/idle analysis; study note: raw `4294967295` idle values are normalized to `-1`, and only rows with `freq_khz > 0` are returned.
