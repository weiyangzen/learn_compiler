# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_geometry_unittest.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_geometry_unittest.cc`
Purpose: regression-tests rect construction, emptiness, cropping, containment with rounded corners, intersection, and approximate equality. Important coverage centers on `Rect` semantics, especially corner-radius containment edge cases. Integration role is to pin the geometry contract that higher-level winscope parsers depend on. Risks/study: tests do not cover `TransformMatrix`, `Region`, or invalid/invertibility behavior, so those paths are less protected here.
