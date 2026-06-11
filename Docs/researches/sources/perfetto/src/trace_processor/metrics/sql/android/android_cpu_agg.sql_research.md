# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_cpu_agg.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_cpu_agg.sql`
Purpose: prepares CPU frequency intervals and joins them with `sched` slices per CPU.

Important symbols/configuration: `cpu_freq_view` uses `LEAD` over `cpufreq` counters; `cpu_freq_sched_per_thread` is a `SPAN_LEFT_JOIN` between scheduler slices and frequency spans.

Dependencies/integration: raw input for CPU metrics and reusable by templated raw-per-core computations.

Risks: relies on `cpufreq` naming on `cpu_counter_track`; uses `trace_end()` as fallback end timestamp.

Study notes: foundational preprocessing step for CPU accounting.
