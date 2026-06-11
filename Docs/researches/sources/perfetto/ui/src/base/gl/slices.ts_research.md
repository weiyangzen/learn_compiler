# Research: sources/perfetto/ui/src/base/gl/slices.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/gl/slices.ts`
- Purpose: WebGL2 instanced slice/rect renderer with pattern support and shader-side clipping.
- Important symbols: `SliceBatch`, `createSliceProgram`, shader uniforms for transforms/clip/row layout, pattern flags from renderer constants.
- Dependencies: geom transform types, renderer `SliceBuffers`/`RowLayout`, GL helpers.
- Integration role: GPU equivalent of `Canvas2DRenderer.drawSlices`, handling large numbers of timeline rectangles efficiently.
- Risks: constructor retrieves attribute locations directly with `gl.getAttribLocation` instead of strict wrapper, so missing attributes return `-1` unchecked. Clamping occurs in shader; incorrect clip/input transforms can silently squash geometry to zero-width.
- Study notes: minimum visible width is enforced in CSS pixels before device-space transform.
