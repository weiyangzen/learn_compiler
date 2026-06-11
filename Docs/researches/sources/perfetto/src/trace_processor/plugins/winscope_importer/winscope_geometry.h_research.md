# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_geometry.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_geometry.h`
Purpose: declares the reusable geometry types for winscope importers and derived tables. Important symbols are `Point`, `Size`, `CornerRadii`, `Rect`, `Region`, `TransformMatrix`, plus `PerfettoHashValue` hooks enabling hash-map dedup trackers. Integration role is shared data representation for rect/transform storage and computations. Risks/study: equality and hashing use exact doubles, while some algorithms use approximate comparisons, so dedup behavior and geometric comparisons are intentionally different.
