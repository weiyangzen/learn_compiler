# Research: sources/perfetto/src/tracing/internal/interceptor_trace_writer.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/internal/interceptor_trace_writer.cc`
Purpose: trace writer used by interceptors, emitting packets to a callback instead of SMB/service IPC. It maintains a trusted packet sequence ID and flushes completed packets into `TracePacketCallbackArgs`.

Important symbols/config: static `next_sequence_id_`, `NewTracePacket()`, `Flush()`, `FinishTracePacket()`, `written()`, and `bytes_written_`. Dependencies are interceptor interfaces, datasource static state, `TraceWriter`, and protozero packet buffering.

Integration/risk notes: `NewTracePacket()` implicitly flushes any previous packet, unlike SMB writers that can hold chunks. `Flush()` has a single-slice fast path and a stitched fallback; correctness depends on `cur_packet_` buffering all bytes until callback dispatch.
