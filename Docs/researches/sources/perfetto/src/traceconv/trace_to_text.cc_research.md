# Research: sources/perfetto/src/traceconv/trace_to_text.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_text.cc`
- Purpose: converts binary trace packets to human-readable text proto, including gzip inputs and nested `compressed_packets`.
- Important symbols: `OnlineTraceToText` with `ProtoRingBuffer`, descriptor pools loaded from embedded trace/winscope descriptors, `TracePacketToText`, and `InputReader`. File type dispatch uses `trace_processor::GuessTraceType`.
- Risk/study notes: `PrintCompressedPackets` fully decompresses nested gzip payloads in memory; unsupported file types and tokenization errors fail the conversion early.
