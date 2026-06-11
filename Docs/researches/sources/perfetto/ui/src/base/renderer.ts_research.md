# Research: sources/perfetto/ui/src/base/renderer.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/renderer.ts`
Purpose: backend-agnostic rendering contract and shared layout/buffer types for high-performance track/chart drawing. Important symbols: pattern flags, `RowLayout`, `rowTopFromLayout()`, `rowHeightFromLayout()`, columnar buffer interfaces (`SliceBuffers`, `StepAreaBuffers`, `MarkerBuffers`), and `Renderer` methods for transforms, clipping, and batched primitives. Dependencies/integration: type-only links to `color` and `geom`; intended to be implemented by Canvas2D/WebGL renderers elsewhere. Risks/study notes: comments encode data-space vs screen-space expectations and are effectively part of the interface contract.
