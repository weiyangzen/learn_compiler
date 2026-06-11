# Research: sources/perfetto/include/perfetto/tracing/trace_writer_base.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/trace_writer_base.h`
- Purpose: abstract single-sequence writer interface for protobuf `TracePacket`s.
- Important symbols: `NewTracePacket`, `FinishTracePacket`, `Flush`, `written`, `drop_count`.
- Dependencies/integration: implemented by normal shared-memory writers and `InterceptorTraceWriter`; consumers include track-event and data-source tracing paths.
- Risks/study notes: packet handle validity is sequence-bound and sensitive to writer lifetime plus subsequent `NewTracePacket()` calls. `Flush` can request a service ACK, but callback delivery is best effort.
