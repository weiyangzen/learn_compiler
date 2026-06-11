# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/tracing_protocol/packet_assembler.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/tracing_protocol/packet_assembler.ts`
Purpose: reassembles fragmented `ReadBuffersResponse.slices` into a protobuf-encoded `Trace` byte stream. Important symbols: `PacketAssembler`, `curPacketSlices`, `pushSlices()`, and constants describing the trace-packet field tag/wire type. Dependencies/integration: used by `TracingProtocol.PacketStream` to turn streaming readback into whole packets suitable for Trace Processor or download. Risks/study notes: malformed streams that never mark `lastSliceForPacket` will leave buffered fragments hanging; the code manually encodes protobuf varints, so any format change would need matching updates.
