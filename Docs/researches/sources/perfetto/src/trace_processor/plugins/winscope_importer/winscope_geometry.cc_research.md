# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_geometry.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_geometry.cc`
Purpose: provides shared 2D geometry utilities used by winscope parsing and visibility/layout computations. Important symbols are numeric thresholds `CLOSE_THRESHOLD`/`EQUAL_THRESHOLD`, `Rect` constructors and predicates (`IsEmpty`, `CropRect`, `ContainsRect`, `IntersectsRect`, `IsAlmostEqual`), and `TransformMatrix` methods (`TransformPoint`, `TransformRect`, `TransformRegion`, `Inverse`, `IsValid`, `Det`). Dependencies are standard math/algorithm headers and pbzero rect decoders. Risks/study: `ContainsRect` includes rounded-corner containment heuristics, `TransformRect` only transforms opposite corners so it assumes axis-preserving transforms rather than arbitrary rotation/shear bounds, and `Inverse()` does not guard against invalid matrices beyond the separate `IsValid()` helper.
