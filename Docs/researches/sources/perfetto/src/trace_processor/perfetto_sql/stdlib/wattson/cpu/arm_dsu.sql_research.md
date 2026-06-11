# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/arm_dsu.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/arm_dsu.sql`
Purpose: derives ARM DSU-related inputs used in CPU power estimation: L3 hit/miss rates and DSU frequency. Important symbols: `_get_rate(event)` normalizes counter semantics for both “count per period” and monotonic counters; `_arm_l3_miss_rate`, `_arm_l3_hit_rate`, and `_arm_l3_rates` create gap-tolerant rate series; `_wattson_dsu_frequency` consumes `linux_devfreq_dsu_counter` or injects a fallback 610000 kHz value for certain Pixel 9 VM traces. Dependencies/integration: uses `linux.devfreq`, interval intersection, device metadata tables such as `_use_devfreq` and `_use_devfreq_for_calc`, and raw `counter/counter_track/metadata`. Risks/study notes: event-name matching is string-specific and brittle; the VM fallback is device- and metadata-gated but still a heuristic; dummy zero-frequency rows exist purely to keep interval joins non-empty.
