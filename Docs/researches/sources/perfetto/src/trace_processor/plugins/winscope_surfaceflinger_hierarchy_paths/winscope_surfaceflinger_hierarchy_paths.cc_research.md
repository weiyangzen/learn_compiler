# Research: sources/perfetto/src/trace_processor/plugins/winscope_surfaceflinger_hierarchy_paths/winscope_surfaceflinger_hierarchy_paths.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_surfaceflinger_hierarchy_paths/winscope_surfaceflinger_hierarchy_paths.cc`
Purpose: implements a static table function that reconstructs ancestor chains for SurfaceFlinger layers from stored snapshot protos. Important symbols are `GetHierarchyPath`, `InsertRows`, and `WinscopeSurfaceFlingerHierarchyPaths`; it base64-decodes each snapshot proto, rebuilds `layers_by_id` via `ExtractLayersById`, and emits rows in ancestor-to-self order. Dependencies are the SF snapshot table, string-pool storage of base64 protos, and the winscope importer plugin. Risks/study: `snapshot_id` is set to loop index `i` rather than an explicit table id field, recursive-cycle handling only breaks on `id == parent`, and decode/expand cost is paid at query time.
