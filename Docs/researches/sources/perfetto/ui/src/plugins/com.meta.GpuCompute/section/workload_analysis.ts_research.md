# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/workload_analysis.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/workload_analysis.ts`
Purpose: registers the “Workload Analysis” section for instruction throughput and pipeline utilization. Key symbols: `registerWorkloadAnalysisSection()`, required metrics `sm__inst_executed.avg.per_cycle_active` and `sm__instruction_throughput...`, many optional pipe-specific counters, and `collapsedByDefault: true`. Dependencies/integration: contributes detailed compute-pipeline metrics and an analysis prompt for optimization guidance. Risks/study notes: metric set is strongly NVIDIA-centric; if only a subset of counters exists, the section still renders but may be sparse.
