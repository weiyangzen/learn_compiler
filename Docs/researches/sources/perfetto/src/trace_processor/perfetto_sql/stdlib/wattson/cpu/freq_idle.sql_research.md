# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/freq_idle.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/freq_idle.sql`
Purpose: materializes the core CPU state used for curve lookup by aligning valid estimation windows, frequency, idle state, and hotplug state. Important symbols: `_valid_window` starts estimation only from the first non-NULL CPU0 frequency; `_idle_freq_materialized` intersects `_valid_window`, `_adjusted_cpu_freq`, `_adjusted_deep_idle`, and `_gapless_hotplug_slices`, then picks curve values from `_filtered_curves_1d`, forcing deepest idle for offline CPUs and zeroing their power. Dependencies/integration: depends on frequency, hotplug, idle, curve utilities, device info, and `intervals.intersect`. Risks/study notes: CPU0 is treated as the anchor for validity, which is a strong trace-format assumption; missing 1D LUT matches are tolerated with a left join because later stages may use 2D curves instead.
