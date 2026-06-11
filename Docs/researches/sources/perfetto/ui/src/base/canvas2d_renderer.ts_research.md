# Research: sources/perfetto/ui/src/base/canvas2d_renderer.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/canvas2d_renderer.ts`
- Purpose: Canvas 2D fallback implementation of the renderer abstraction when WebGL is unavailable.
- Important symbols: `Canvas2DRenderer`, `pushTransform`, `clip`, `drawMarkers`, `drawSlices`, `drawStepArea`, `resetTransform`, `clear`, plus cached `getHatchedPattern`.
- Dependencies: `Color`, `Transform1D/2D`, and renderer-layer types/constants like `RECT_PATTERN_HATCHED`, `RECT_PATTERN_FADE_RIGHT`, `rowTopFromLayout`, `rowHeightFromLayout`.
- Integration role: mirrors the GPU renderer’s row-layout, pattern, transform, and clipping behavior in CPU/canvas space.
- Risks: culling/clamping math divides by `t.scaleX/scaleY`; zero or negative scales would be fragile. Pattern/fade logic resets cached fill color state manually. Uses `document.createElement('canvas')`, so this path is DOM-bound.
- Study notes: clip bounds are stored in physical post-transform coordinates to keep CPU-side culling aligned with active transforms.
