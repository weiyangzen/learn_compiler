# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/ui/continuous_estimates.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/ui/continuous_estimates.sql`
Purpose: post-processes `_system_state_mw` into coalesced counter-like tracks with adjacent equal values merged, mainly for UI and downstream attribution convenience. Important symbols: `_get_continuous_estimates(rail)` wraps `counter_leading_intervals!`; the file materializes separate tables for `cpu0_mw`..`cpu7_mw`, `dsu_scu_mw`, `gpu_mw`, and `tpu_mw`, with CPU tables carrying a `cpu` column. Dependencies/integration: depends on `counters.intervals` and the full subsystem estimate table. Risks/study notes: this is a representation optimization, not a new model; consumers relying on exact original segmentation should stay on `_system_state_mw`.
