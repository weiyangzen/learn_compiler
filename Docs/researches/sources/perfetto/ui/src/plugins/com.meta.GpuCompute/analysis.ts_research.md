# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/analysis.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/analysis.ts`
Purpose: defines the optional analysis-provider extension point for the GPU Compute plugin. Key symbols: `PerformanceAnalysisResult`, `AnalysisCache`, `AnalysisProvider`, and `AnalysisProviderHolder`. Dependencies/integration: consumed by `com.meta.GpuCompute/index.ts` and details rendering to inject analysis tabs/buttons when a provider is registered. Risks/study notes: holder supports only one provider and silent replacement; no unregister/lifecycle logic.
