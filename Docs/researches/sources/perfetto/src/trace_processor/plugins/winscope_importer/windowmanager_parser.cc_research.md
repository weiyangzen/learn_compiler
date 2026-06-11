# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_parser.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_parser.cc`
Purpose: ingests one WM trace entry into trace-processor tables. Key flow is `Parse` -> `InsertSnapshotRow` -> `hierarchy_walker_.ExtractWindowContainers` -> `InsertWindowContainerRows`, with helper `InsertRectRows`, `MaybeInsertIdentityTransformRow`, and `InsertWindowContainerArgs`; base64-encoded pruned protos are stored for later proto-to-args expansion. Dependencies are `WinscopeContext`, `WindowManagerHierarchyWalker`, `windowmanager_proto_clone`, winscope tables, args tracking/parsing, and stats tracking. Risks/study: a snapshot row is inserted before hierarchy parse success is known, parse failure increments stats and returns without child rows, and every proto blob is base64-interned which can be storage-heavy.
