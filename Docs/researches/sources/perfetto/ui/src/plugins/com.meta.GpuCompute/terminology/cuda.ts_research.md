# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/terminology/cuda.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/terminology/cuda.ts`
- Purpose: defines CUDA-specific terminology labels by calling `createTerminology('CUDA', ...)`.
- Important symbols: exported `cudaTerminology` object provides display variants for `gpu`, `thread`, `warp`, `block`, `grid`, `sm`, `streamingMultiprocessor`, `sharedMem`, and `tensor`.
- Dependencies/integration: depends only on `createTerminology` from local terminology infrastructure; intended to populate `TerminologyRegistry`.
- Risks: purely static data, but correctness of UI wording depends on downstream registration and selection.
- Study notes: CUDA vocabulary maps to canonical NVIDIA terms like `warp`, `block`, `grid`, and `SM`.
