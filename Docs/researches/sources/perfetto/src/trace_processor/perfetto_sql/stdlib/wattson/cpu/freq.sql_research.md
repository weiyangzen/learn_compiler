# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/freq.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/freq.sql`
Purpose: normalizes CPU frequency counters into gap-aware per-CPU slices. Important symbols: `_adjusted_cpu_freq` joins `cpu_frequency_counters` with `_dev_cpu_policy_map`, prepends NULL-frequency slices from `trace_start()` to first observed frequency per CPU, and synthesizes full-trace NULL slices for CPUs that never emit a counter. Dependencies/integration: relies on `linux.cpu.frequency` and device CPU-policy mapping. Risks/study notes: NULL frequency is used as “unknown,” not zero; interval consumers must distinguish that correctly; CPUs absent from `_dev_cpu_policy_map` are ignored entirely.
