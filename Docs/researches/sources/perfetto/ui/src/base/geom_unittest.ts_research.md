# Research: sources/perfetto/ui/src/base/geom_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/geom_unittest.ts`
- Purpose: exercises vector math, rectangle operations, and transform composition.
- Important coverage: point/size polymorphism, intersection, expansion, translation, containment, factory constructors, boundary semantics for `containsPoint`, and `Transform2D.compose`.
- Dependencies: `Vector2D`, `Rect2D`, `Bounds2D`, `Transform2D`.
- Integration role: locks down geometry behavior relied on by renderer/layout code.
- Risks: intentionally skips non-overlapping intersection behavior.
- Study notes: `containsPoint` is inclusive on left/top and exclusive on right/bottom.
