# Research: sources/perfetto/ui/src/plugins/dev.perfetto.GpuByProcess/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.GpuByProcess/index.ts`
- Purpose: per-process GPU view that groups `gpu_slice` activity under process nodes, with CUDA/HIP-specific device/context/stream hierarchies and a fallback per-hardware-queue layout.
- Important symbols:
  `discoverCudaHipTracks`, `discoverFallbackTracks`, `discoverApiTracks`, `LeafTrack`, `PathPart`.
- Dependencies: `SliceTrack`, `SourceDataset`, `Gpu`, `ProcessThreadGroupsPlugin`, `ThreadSliceDetailsPanel`.
- Integration role: complements the global GPU plugin by projecting GPU work into process-centric workspace organization.
- Risks:
  API-specific discovery is currently only CUDA/HIP; fallback must stay in sync with any future API discoverers or it will double-classify slices.
  several SQL predicates use `extract_arg(...)` in subqueries and raw interpolation.
  generated URIs/path keys depend on numeric identifiers staying process-scoped as comments describe.
- Study notes: explicit `ORDER BY ts` in custom subqueries is important because SliceTrack’s mipmap operator assumes sorted timestamps; hierarchy collapses device/context levels when only one distinct value exists.
