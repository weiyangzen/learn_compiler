# Research: sources/perfetto/src/tracing/service/packet_stream_validator.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/packet_stream_validator.cc`
- Purpose: validates producer-supplied `TracePacket` byte streams at top-level field granularity, rejecting malformed packets and reserved/trusted fields.
- Important symbols: `kReservedFieldIds` lists forbidden top-level `TracePacket` fields; internal `ProtoFieldParserFSM` parses wire format incrementally across slices; `PacketStreamValidator::Validate()` feeds slices, tracks skip lengths for fixed/length-delimited fields, and logs parser state on failure.
- Dependencies/integration: uses `Slice` streams from producer data, protozero wire-format helpers, and generated `TracePacket` field numbers; designed as a fast path and called on untrusted producer output.
- Risks/study notes: only top-level fields are inspected, submessages are skipped wholesale; parser correctness and performance are both important, called out by the benchmark comment.
