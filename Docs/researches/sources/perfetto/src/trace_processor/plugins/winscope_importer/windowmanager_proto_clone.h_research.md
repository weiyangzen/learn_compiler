# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_proto_clone.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_proto_clone.h`
Purpose: exposes the three pruning clone entrypoints used elsewhere in the importer. Integration is narrow and ABI-relevant because callers rely on returned `std::vector<uint8_t>` blobs matching pbzero serialization. Risks/study: header surface is intentionally small; deeper pruning behavior is entirely in the `.cc`, so future schema additions must update that implementation.
