# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_geometry_test_utils.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_geometry_test_utils.h`
Purpose: provides small helpers for geometry tests to fill generated protobufs from `geometry::Rect` and `CornerRadii`. Important symbols are `UpdateRect`, `UpdateCornerRadii`, and `IsCornerRadiiEqual`, with dependencies on generated `protos::gen::*` test-time message classes. Integration role is test scaffolding only. Risks/study: conversions cast doubles to `float`/`int32_t`, so tests using these helpers inherently accept serialization precision loss.
