# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/launch_statistics.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/launch_statistics.ts`
Purpose: registers the “Launch Statistics” section for kernel launch configuration metadata. Key symbols: `registerLaunchStatisticsSection()` and its single table over launch metrics like `workgroup_size`, `grid_size`, `registers_per_thread`, and shared-memory settings. Dependencies/integration: contributes section metadata to `SectionRegistry`; no counter metrics. Risks/study notes: visibility hinges on required `workgroup_size` and `grid_size`; metric IDs are vendor/toolchain-specific and must exist as slice args.
