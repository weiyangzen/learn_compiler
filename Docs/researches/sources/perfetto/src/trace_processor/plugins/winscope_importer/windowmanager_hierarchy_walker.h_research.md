# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_hierarchy_walker.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_hierarchy_walker.h`
Purpose: defines the flattened WM data model and traversal API. Important symbols are `ExtractedRect`, `ExtractedWindowContainer`, `ExtractResult`, `kErrorMessageMissingField`, and the private parse helpers. Integration role is as the main structural adapter between raw WM protos and storage-table insertion. Risks/study: `container_type` is encoded as a `StringPool::Id` rather than a dedicated enum, and the class keeps mutable traversal state, so reuse expectations should be checked if called concurrently or across partial parses.
