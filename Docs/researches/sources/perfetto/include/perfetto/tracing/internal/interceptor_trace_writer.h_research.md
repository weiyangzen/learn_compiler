# Research: sources/perfetto/include/perfetto/tracing/internal/interceptor_trace_writer.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/interceptor_trace_writer.h`
- Purpose: `TraceWriterBase` implementation that buffers packets on the heap and forwards serialized bytes to an interceptor callback.
- Important symbols: `InterceptorTraceWriter`, `NewTracePacket`, `FinishTracePacket`, `Flush`, `written`, `drop_count`, `tls_`, `packet_callback_`, `cur_packet_`, `sequence_id_`, static `next_sequence_id_`.
- Dependencies/integration: used when `DataSourceState.interceptor_id` routes a session away from normal shared-memory writers; depends on `InterceptorBase::ThreadLocalState` and `TracePacket` pbzero types.
- Risks/study notes: unlike normal writers this is heap-backed, so performance/memory characteristics differ. `sequence_id_` implies packet-sequence semantics still matter for intercepted output.
