# Research: sources/perfetto/src/trace_processor/plugins/art_heap_graph_functions/BUILD.gn

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/art_heap_graph_functions/BUILD.gn`
Builds a plugin exposing ART heap graph helper SQL functions, with dependencies on plugin core, sqlite, storage, and JSON serialization. The target has no explicit unit tests in this subset. Study note: this plugin is intentionally storage-backed, not a pure SQL/utility layer.
