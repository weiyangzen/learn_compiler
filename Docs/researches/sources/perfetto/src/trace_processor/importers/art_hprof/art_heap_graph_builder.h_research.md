# Research: sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph_builder.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph_builder.h`
- Purpose: declares the HPROF byte-reading abstraction, debug stats, graph resolver interface, and graph builder.
- Important symbols: `ByteIterator` is the parser’s data-source contract; `DebugStats::Write` maps counters into `stats::...`; builder methods are explicitly organized by phase.
- Dependencies/integration: central header tying together model/types/storage/context; `GetFieldTypeSize` is a shared utility for both parsing and resolving.
- Risks/study notes: `ByteIterator::ReadId` only makes sense for 4- or 8-byte IDs in the visible implementation, so odd HPROF ID widths would be unsupported unless another iterator handles them.
