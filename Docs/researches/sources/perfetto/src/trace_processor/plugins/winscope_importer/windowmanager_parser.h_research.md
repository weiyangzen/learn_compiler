# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_parser.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_parser.h`
Purpose: declares the WM parser and its private row insertion helpers. Important fields are the borrowed `WinscopeContext*`, embedded `WindowManagerHierarchyWalker`, `ProtoToArgsParser`, and cached optional identity `transform_id_`. Integration role is as the WM extension entrypoint called by `WinscopeModule`. Risks/study: the parser owns mutable cached state (`transform_id_`) across parses, so behavior assumes one parser instance per trace-processing context.
