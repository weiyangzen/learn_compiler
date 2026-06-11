# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/occupancy.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/occupancy.ts`
Purpose: registers the “Occupancy” section, combining launch limits with achieved/theoretical warp occupancy metrics. Key symbols: `registerOccupancySection()`, required rows `sm__maximum_warps_per_active_cycle_pct` and `sm__warps_active.avg.pct_of_peak_sustained_active`, and avg aggregations for achieved metrics. Dependencies/integration: contributes one section plus an analysis prompt with interpretation heuristics. Risks/study notes: heuristics in the prompt are architecture-opinionated; if required metrics are absent, the whole table disappears.
