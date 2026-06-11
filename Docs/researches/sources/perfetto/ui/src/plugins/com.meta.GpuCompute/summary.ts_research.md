# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/summary.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/summary.ts`
- Purpose: implements the GPU Compute “Summary” table, including SQL-backed kernel launch aggregation (`fetchKernelSummaryRows`) and a Mithril component (`KernelSummarySection`) for sortable, paginated display.
- Important symbols: `SummaryRow` is the row contract; `SummaryState` caches fetched rows, maxima for proportional bars, sort state, and launch-order mapping; `renderRelPercentBar` normalizes raw values against per-column maxima.
- Dependencies/integration: queries Perfetto trace data through `Engine`, uses `GpuComputeContext.sectionRegistry` to resolve well-known metric IDs, `COMPUTE_RENDER_STAGE_CATEGORY` to restrict `gpu_slice`, and UI helpers from `details.ts`, `humanize.ts`, and shared widgets/icons.
- SQL shape: builds a CTE over `gpu_slice` and `counter`, then extracts slice args like `kernel_demangled_name`, `registers_per_thread`, and `launch.grid_size.*`; duration falls back to `cs.dur` when no metric counter exists.
- Risks: SQL is assembled via string interpolation of metric names without escaping, so correctness depends on trusted registry contents; `rows.sort((a, b) => a.id - b.id)` contradicts the comment about launch-order sorting and could diverge if slice IDs are not chronological; `Number(...)` coercion treats non-numeric strings as `NaN`, which then affects sorting/render fallback.
- Study notes: pagination is client-side over the full fetched set; missing/non-finite metrics are intentionally pushed to sort edges and rendered as em dash or zero-width bar labels.
