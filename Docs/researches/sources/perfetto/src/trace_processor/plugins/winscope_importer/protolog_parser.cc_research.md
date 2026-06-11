# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_parser.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_parser.cc`
- Purpose: parses ProtoLog viewer config and message packets into `ProtoLogTable`.
- Important symbols: constructor interns level strings once; `ParseProtoLogMessage` deinterns string params/stacktraces via `PacketSequenceStateGeneration`, inserts a placeholder row, decodes message via `ProtoLogMessageDecoder`, then mutates the reserved row through `PopulateReservedRowWithMessage`; `ParseAndAddViewerConfigToMessageDecoder` seeds decoder state.
- Dependencies: pbzero protolog and interned-data decoders, storage/string-pool, packet-sequence interned lookup, stats.
- Integration role: runtime bridge between incremental-state viewer config and final human-readable protolog rows.
- Risks: missing interned entries are treated as “shouldn’t happen” soft errors; row is inserted before decode, so decode failure leaves a sparse/default row; `args_parser_` is constructed but unused in visible code.
- Study notes: parsing assumes viewer config is processed during tokenization before message packets are parsed.
