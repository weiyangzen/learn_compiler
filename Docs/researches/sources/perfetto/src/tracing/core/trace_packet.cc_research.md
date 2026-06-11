# Research: sources/perfetto/src/tracing/core/trace_packet.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/trace_packet.cc`
Purpose: small value-type implementation for storing a trace packet as one or more slices and producing raw bytes or a root-trace preamble. It mainly manages ownership/move behavior and serialization helpers.

Important symbols/config: `AddSlice`, `Clear`, `GetProtoPreamble()`, `GetRawBytes()`, and `buffer_index_for_stats_`. Dependencies are minimal: `protozero::proto_utils` for tag/varint encoding and base logging for assertions.

Integration/risk notes: this is a utility used for packet transport/storage rather than SMB coordination. The key invariant is that `size_` must remain the sum of slice sizes; `GetProtoPreamble()` assumes the root `Trace.packet` field tag fits in one byte.
