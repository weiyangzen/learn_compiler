# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/estimates.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/estimates.sql`
Purpose: combines CPU, GPU, and TPU subsystem estimates into one system-state power table and exposes a macro for windowed average component power. Important symbols: `_cpu_gpu_system_state_mw` and `_cpu_gpu_tpu_system_state_mw` use `SPAN_OUTER_JOIN` to tolerate empty subsystems; `_system_state_mw` is the normalized base table; `_wattson_base_components_avg_mw(window_table)` computes duration-weighted averages plus CPU-policy IDs for each requested period. Dependencies/integration: depends on subsystem estimate modules, device info, utilities, and `intervals.intersect`. Risks/study notes: `SPAN_OUTER_JOIN` behavior is essential because missing GPU/TPU data is expected; `_wattson_base_components_avg_mw` assumes input windows contain `period_id`, `ts`, and `dur` and does no schema checking.
