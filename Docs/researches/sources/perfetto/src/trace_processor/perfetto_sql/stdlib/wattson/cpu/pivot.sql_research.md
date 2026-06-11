# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/pivot.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/pivot.sql`
Purpose: pivots per-CPU state into a wide, interval-aligned system-state table and derives hashes plus dependency inputs for later LUT lookups. Important symbols: `_cpu_stats_subquery` emits per-CPU slices with curve/static/freq/idle columns or a synthetic all-deep-idle row if the CPU is absent; `_all_stats` intersects eight CPU tables with DSU frequency, L3 rates, and suspend state; `_w_independent_cpus_calc` computes `config_hash`, `policy_cpus_on_mask`, and `static_1d`; `_w_dependent_cpus_unique` deduplicates configs and computes dependency votes/defaults/DSU overrides for 2D curves. Dependencies/integration: central join point for arm_dsu, freq_idle, hotplug/suspend, curve utilities, device mappings, and helper bitmask macros. Risks/study notes: heavily hardcoded for eight CPUs and many repeated columns; dependency voting only considers dep CPUs whose idle state equals `-1`; DSU-dependent CPUs get a synthetic dep policy `255`, which must stay aligned with `_dsu_dep!()`.
