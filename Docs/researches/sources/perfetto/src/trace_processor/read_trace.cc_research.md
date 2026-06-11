# Research: sources/perfetto/src/trace_processor/read_trace.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/read_trace.cc`
Purpose: provides top-level trace reading helpers and trace decompression utilities. Important symbols are `ReadTrace`, `DecompressTrace`, and local `SerializingProtoTraceReader`, which re-wraps tokenized packets into a `Trace` message when decompressing outer gzip streams. Dependencies include `TraceProcessor`, `ChunkedTraceReader`, `ProtoTraceTokenizer`, gzip parsing/decompression helpers, and protozero trace packet helpers. Risks/study: `DecompressTrace` only supports gzip and proto traces, and inner `compressed_packets` streams are decompressed packet-by-packet with decompressor resets between streams.
