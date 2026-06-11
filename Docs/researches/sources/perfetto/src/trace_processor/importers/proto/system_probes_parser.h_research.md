# Research: sources/perfetto/src/trace_processor/importers/proto/system_probes_parser.h

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/system_probes_parser.h`
Declares the parser API and the private helpers/state needed for incremental sysprobe interpretation. Key state includes interned argument keys for ARM CPU metadata and slab stats, cached meminfo/vmstat label tables, current `page_size_`, disk delta state, and deduplication of interrupt IDs. Study note: because this parser owns mutable rolling state, parsing order matters for some counters even though inputs are protobuf messages.
