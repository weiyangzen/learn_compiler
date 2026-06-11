# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/terminology/opencl.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/terminology/opencl.ts`
- Purpose: defines OpenCL-oriented terminology labels for the GPU Compute UI.
- Important symbols: exported `openclTerminology` remaps concepts like `thread -> work-item`, `block -> work-group`, `grid -> NDRange`, `sm -> CU`, and `sharedMem -> local memory`.
- Dependencies/integration: same pattern as CUDA file, using `createTerminology`; expected to be selectable through the toolbar terminology dropdown.
- Risks: static label table only; any mismatch is semantic rather than behavioral.
- Study notes: shows the plugin is architecture-neutral at the UI layer and relies on terminology substitution instead of branching component logic.
