# Research: sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_tokenizer.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_tokenizer.h`
- Purpose: declares the FXT tokenizer as a `ChunkedTraceReader`.
- Important symbols: `ProviderInfo` with per-provider `string_table`, `thread_table`, `ticks_per_second`, and lookup helpers; members `stream_`, `parser_`, `leftover_bytes_`, `proto_trace_reader_`, `providers_`, `current_provider_`.
- Dependencies: common chunked reader/clock/sorter infrastructure, `FuchsiaRecord`, `FuchsiaTraceParser`, `ProtoTraceReader`, `TraceStorage`.
- Integration role: owns both the sorted FXT event path and the embedded Perfetto proto path.
- Risks: provider lookup helpers default to null string / `{0,0}` thread info, so unresolved refs can propagate as empty values unless caller explicitly checks stats.
