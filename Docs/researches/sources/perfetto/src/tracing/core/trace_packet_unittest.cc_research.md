# Research: sources/perfetto/src/tracing/core/trace_packet_unittest.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/trace_packet_unittest.cc`
Purpose: verifies slice accumulation, reconstruction, corruption detection, proto preamble encoding, move semantics, and `Clear()`. It uses generated protobuf types as the oracle for parse correctness.

Important symbols/config: tests `Simple`, `Sliced`, `Corrupted`, `GetProtoPreamble`, `MoveOperators`, and `Clear`. Dependencies are generated `Trace`, `TracePacket`, and `TestEvent` protos plus gtest.

Study notes: this file confirms `TracePacket` is intentionally a thin byte container, not a semantic protobuf wrapper. The preamble test is especially useful because it proves emitted bytes can be embedded directly into a serialized root `Trace` message.
