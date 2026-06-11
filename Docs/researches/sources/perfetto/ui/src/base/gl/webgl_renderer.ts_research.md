# Research: sources/perfetto/ui/src/base/gl/webgl_renderer.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/gl/webgl_renderer.ts`
- Purpose: top-level WebGL-backed implementation of the shared `Renderer` interface, with paired Canvas2D state for clipping/transforms.
- Important symbols: `WebGLRenderer`, `pushTransform`, `drawMarkers`, `drawSlices`, `drawStepArea`, `clip`, `clear`.
- Dependencies: renderer interfaces/types, `DisposableStack`, `SliceBatch`, `ChevronBatch`, `StepAreaBatch`, `Color`, `Transform1D/2D`.
- Integration role: orchestrates the GPU renderer and keeps Canvas2D in sync for any remaining 2D operations.
- Risks: `drawMarkers` ignores the supplied `MarkerRenderFunc`, so this implementation is effectively specialized to chevrons/buffer-driven markers. `clip()` disables scissor outright on dispose rather than restoring nested prior state.
- Study notes: keeps separate logical transform and clip state in JS; GL scissor uses physical canvas coordinates with Y flip.
