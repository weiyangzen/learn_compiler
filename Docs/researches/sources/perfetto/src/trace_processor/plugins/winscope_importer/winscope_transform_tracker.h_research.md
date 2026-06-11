# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_transform_tracker.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_transform_tracker.h`
Purpose: declares the transform dedup tracker. Important members are the borrowed context pointer and flat hash map keyed by `geometry::TransformMatrix`. Integration role is identical to rect tracker but for transform tables. Risks/study: like the rect tracker, the API takes a non-const reference without an obvious need.
