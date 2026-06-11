# Research: sources/perfetto/src/tracing/core/trace_writer_for_testing.h

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/trace_writer_for_testing.h`
Purpose: public declaration of the testing trace writer. It mirrors the `TraceWriter` interface while exposing helpers to retrieve decoded packets.

Important symbols/config: `GetAllTracePackets()`, `GetOnlyTracePacket()`, and internal `ScatteredHeapBuffer`/`ScatteredStreamWriter` members. Comments clarify the `TakeStreamWriter()` mode where the stream knows the true size and `cur_packet_->size_field()` becomes the start marker.

Study notes: use this header when a test needs protobuf output without producer/service/shared-memory machinery. The most important mental model is that packet lifetime is owned by the writer, while `TracePacketHandle` only borrows it.
