# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_views_extractor.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_views_extractor.cc`
Purpose: converts a `ViewCapture` snapshot into a DFS-ordered `std::vector<ViewDecoder>` so later logic can process views parent-before-child. Key symbols are `ROOT_PARENT_ID = -1`, `ExtractNodeIdsDfs`, and `ExtractViewsTopToBottom`, which builds `child_ids_by_parent` plus `views_by_id` and then moves decoders out in traversal order. Dependencies are pbzero decoders from the header and insertion order from `snapshot_decoder.views()`. Risks/study: missing or multiple roots collapse to the last `parent_id == -1` node seen, missing referenced children are silently skipped, and the “top-to-bottom drawing order” claim is really DFS hierarchy order, not an explicit z-sort.
