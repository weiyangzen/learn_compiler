# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_hierarchy_walker.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_hierarchy_walker.cc`
Purpose: walks `WindowManagerTraceEntry` protobuf hierarchies and flattens them into `ExtractedWindowContainer` rows plus optional geometry. Important symbols are `ExtractWindowContainers`, the family of `Parse*Proto` methods, `ParseIdentifierProto`, mutable traversal state `current_display_id_`/`current_rect_depth_`, and container-type string IDs interned in the constructor. Dependencies include pbzero Android WM protos, `StringPool`, `windowmanager_proto_clone` for child-pruned proto blobs, and `base::Status`/`RETURN_IF_ERROR` for validation flow. Integration role is to normalize the nested WM dump into parser-friendly rows for `WindowManagerParser`. Risks/study: parsing is stateful across recursive descent, only some fields are validated before use, name overrides strip only `"Starting "` and `"Waiting For Debugger: "`, and any child parse error sets a coarse `has_parse_error` that causes callers to drop the whole container expansion.
