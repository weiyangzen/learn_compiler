# Research: sources/perfetto/ui/src/base/geom.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/geom.ts`
- Purpose: foundational 2D geometry and transform library.
- Important symbols: `Point2D`, `Vector2D`, `Rect2D`, bounds/size interfaces, `Transform1D`, `Transform2D`, `Transform2D.compose`, `Transform2D.toMat3`.
- Dependencies: none.
- Integration role: shared math substrate for DOM hit-testing, canvas layout, and WebGL coordinate transforms.
- Risks: `Rect2D.intersect` on non-overlapping rects is documented as effectively undefined and may yield inverted rectangles. `Transform2D.compose` assumes simple scale+translate composition only.
- Study notes: `Transform2D.toMat3` emits column-major data intended for `uniformMatrix3fv`; comments explicitly define transform semantics.
