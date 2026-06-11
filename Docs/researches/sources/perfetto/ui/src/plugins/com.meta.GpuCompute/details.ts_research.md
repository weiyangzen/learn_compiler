# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/details.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/details.ts`
Purpose: core fetch/render path for GPU compute kernel metrics, including SQL assembly, row reduction, humanization, baseline comparison, and details-tab rendering. Key symbols: `COMPUTE_RENDER_STAGE_CATEGORY`, `COMPUTE_COUNTER_GROUP_ID`, `buildKernelQuery()`, `reduceKernelRows()`, `buildMetricSectionData()`, `fetchSelectedKernelMetricData()`, `renderPercentBar()`, `renderMetricResultTable()`, `renderSectionList()`, and `KernelMetricsSection`. Dependencies/integration: depends on terminology and section registries, `humanize.ts`, Mithril widgets, and optional `AnalysisProvider`. Risks/study notes: baseline matching is by `metric_label`, not stable metric ID; counter joins over `[ts, ts+dur)` may be expensive; query/load path has no explicit cancellation, so stale async data is possible.
