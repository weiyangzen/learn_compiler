# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/index.ts`
Purpose: plugin entry and controller for GPU compute summary/details/analysis tabs, selection-following, baseline comparison, terminology, and section registration. Key symbols: `GpuComputeContext`, inner `Compute` class, `selectionSlot` with `QuerySlot`, baseline caches, `setSliceId()`, `refresh()`, `render()`, `registerAnalysisProvider()`, and `onTraceLoad()`. Dependencies/integration: depends on `details.ts`, `summary.ts`, `toolbar.ts`, terminology registries, section registries, and query-serialization helpers. Risks/study notes: state is spread across async methods and render-time selection polling; `getContext()` returns a fresh default context, not the live `Compute.ctx`; only the first returned kernel metric set is displayed in details mode.
