# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/terminology/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/terminology/index.ts`
- Purpose: provides the terminology type system and runtime registry for GPU architecture-specific wording.
- Important symbols: `Term` and `Terminology` interfaces define required label variants; `TerminologyRegistry` stores implementations by ID and exposes `register`, `getIds`, `getAll`, `getOptions`, and fallback `get`; `createTerminology` is a typed constructor helper.
- Dependencies/integration: no external runtime dependencies; consumed by the GPU Compute plugin toolbar and summary/detail views to swap wording dynamically.
- Risks: `TerminologyRegistry.get` silently falls back to the first registered terminology if the requested ID is missing, which can mask configuration errors; throws only when registry is empty.
- Study notes: terminology completeness is enforced structurally at compile time because `createTerminology` requires every field.
