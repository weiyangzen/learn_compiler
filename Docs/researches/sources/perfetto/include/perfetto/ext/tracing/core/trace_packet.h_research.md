# Research: sources/perfetto/include/perfetto/ext/tracing/core/trace_packet.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/trace_packet.h`
Wrapper around one protobuf-encoded `TracePacket` stored as multiple `Slice`s. Important APIs are raw slice access, `AddSlice`, `GetProtoPreamble`, raw-byte stitching, and optional `buffer_index_for_stats`; the class is optimized for transport/storage without decoding. Risks are moved-from semantics depending on careful implementation, and packet contents remaining opaque/borrowed unless slices own their memory.
