# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/gpu/estimates.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/gpu/estimates.sql`
Purpose: resolves GPU power estimates by matching GPU frequency/power-state slices to filtered GPU curves. Important symbols: `_gpu_estimates_mw` joins `_gpu_freq_idle` with `_gpu_filtered_curves` on `(freq_khz, idle)` and emits `gpu_mw`. Dependencies/integration: fed by GPU state construction and curve normalization, and later merged into `_system_state_mw` and task attribution. Risks/study notes: the join is inner, so unmodeled `(freq, power_state)` combinations vanish rather than defaulting to zero; output ordering by `ts` helps readability but is not itself a correctness guarantee.
