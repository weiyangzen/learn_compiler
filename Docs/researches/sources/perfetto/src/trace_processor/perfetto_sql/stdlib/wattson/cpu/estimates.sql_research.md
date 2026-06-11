# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/estimates.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/estimates.sql`
Purpose: converts normalized CPU configuration state into per-slice power estimates. Important symbols: `_unique_estimates_mw` resolves each unique `config_hash` against 2D CPU LUTs, static cluster cost, L3 hit/miss coefficients, and interconnect cost; `_cpu_estimates_mw` joins those unique results back onto `_w_independent_cpus_calc` and computes `dsu_scu_mw`, including L3 count-based dynamic power. Dependencies/integration: depends on pivoted CPU state from `wattson.cpu.pivot`, filtered curve tables from `wattson.curves.utils`, and device policy metadata. Risks/study notes: implementation is fixed-width for 8 CPUs; many joins assume missing curves are acceptable via `coalesce`, which can silently flatten unsupported configurations; `slices.dur > 0` guards division in the L3 term and should be preserved.
