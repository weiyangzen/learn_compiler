# Research: sources/perfetto/ui/src/base/bezier_arrow.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/bezier_arrow.ts`
- Purpose: canvas utility for rendering curved arrows with configurable arrowheads and auto-orientation.
- Important symbols/config: types `CardinalDirection`, `ArrowHeadOrientation`, `ArrowHeadShape`, `ArrowHeadStyle`; core API `drawBezierArrow()` plus helpers `getOri()`, `drawArrowEnd()`, `orientationToAngle()`, `orientationToUnitVector()`, `drawTriangle()`, and `drawCircle()`.
- Dependencies/integration: depends on `Point2D`/`Vector2D` from `geom`, `assertUnreachable`, and the browser canvas API; likely intended for diagram-like UI such as graph/node editors.
- Risks/study notes: auto-orientation uses endpoint deltas rather than actual bezier tangents; circle arrowheads do not retreat the line, so the stroke reaches the center of the circle rather than stopping short.
