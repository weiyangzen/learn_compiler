# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/styles.scss

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/styles.scss`
Purpose: styling for GPU Compute summary/details/toolbar UI. Key symbols: `.pf-gpu-compute__metric-table`, percent-bar classes, summary-table styles, and toolbar/tab-strip layout. Dependencies/integration: imported by the GPU Compute plugin and aligned with render helpers in `details.ts`/`toolbar.ts`/`summary.ts`. Risks/study notes: some colors are hardcoded (`#4ca0dc`, `#22c55e`) instead of theme variables; layout uses fixed-width table columns and a custom `color_hover(...)` SCSS function that depends on the build environment.
