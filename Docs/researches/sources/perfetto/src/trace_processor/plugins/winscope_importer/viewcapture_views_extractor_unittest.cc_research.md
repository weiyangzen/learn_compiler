# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_views_extractor_unittest.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_views_extractor_unittest.cc`
Purpose: validates root discovery and DFS ordering for `ExtractViewsTopToBottom`. Key test helper `CheckExtractionTopToBottom` decodes a built snapshot, extracts views, and compares only `id()` order; dependencies are `SnapshotProtoBuilder`, `View`, and gTest. Integration role is regression coverage for hierarchy reconstruction before visibility logic consumes the order. Risks/study: tests cover only happy-path trees and do not exercise duplicate roots, missing parents, cycles, or disconnected subtrees.
