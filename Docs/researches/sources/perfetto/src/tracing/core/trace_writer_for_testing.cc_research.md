# Research: sources/perfetto/src/tracing/core/trace_writer_for_testing.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/trace_writer_for_testing.cc`
Purpose: in-memory `TraceWriter` implementation for tests, backed by `ScatteredHeapBuffer` instead of SMB. It writes packets with an explicit root-trace field preamble so the buffer is directly decodable as a sequence of `TracePacket`s.

Important symbols/config: `delegate_`, `stream_`, `cur_packet_`, `NewTracePacket()`, `FinishTracePacket()`, `GetAllTracePackets()`, and `GetOnlyTracePacket()`. Dependencies include protozero stream/root-message APIs and generated trace protos.

Integration/risk notes: unlike `TraceWriterImpl`, `Flush()` is synchronous and only validates packet finalization. `written()`/`drop_count()` currently return `0`, so this class is for content inspection rather than behavioral parity on stats.
