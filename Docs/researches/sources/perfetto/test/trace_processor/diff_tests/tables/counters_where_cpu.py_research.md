# Research: sources/perfetto/test/trace_processor/diff_tests/tables/counters_where_cpu.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/tables/counters_where_cpu.py`
Purpose: synthetic trace generator for filtering CPU counters by CPU id. It emits cpufreq samples on CPUs 1 and 2 after a single ftrace packet and writes the serialized trace to stdout. Integration role: feeds tests that join `counter` with `cpu_counter_track` and validate CPU-scoped filtering. Risk: narrow fixture shape; it validates only simple per-CPU disambiguation.
