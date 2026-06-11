# Research: sources/perfetto/ui/src/base/gl/chevrons.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/gl/chevrons.ts`
- Purpose: WebGL2 instanced renderer for chevron-style markers using signed distance fields.
- Important symbols: `ChevronBatch`, `createChevronTexture`, `createBatchProgram`, shader sources, SDF constants (`SDF_TEX_SIZE`, `SDF_SPREAD`, `SDF_PADDING`), `CHEVRON_VERTICES`.
- Dependencies: local SDF helpers, geom types, renderer types, and WebGL helper functions.
- Integration role: GPU path for marker rendering in the modern renderer, replacing 2D callback-based marker drawing.
- Risks: assumes WebGL2 integer attributes and instancing support; fragment AA formula uses `u_viewScale.y` in denominator for width-based smoothing, which is easy to get wrong under nonuniform scaling. No explicit disposal of GL resources.
- Study notes: marker vertical placement is computed in the vertex shader from `RowLayout`, matching CPU renderer row formulas.
