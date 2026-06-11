# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/tracing_protocol/consumer_ipc_tracing_session.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/tracing_protocol/consumer_ipc_tracing_session.ts`
Purpose: concrete `TracingSession` implementation over the Perfetto consumer IPC protocol, including start/stop/cancel/readback/snapshot. Important symbols: `ConsumerIpcTracingSession`, static `create()`, `stop()`, `cancel()`, `getBufferUsagePct()`, `snapshot()`, and `readAllTraceBytes()`. Dependencies/integration: talks to `TracingProtocol`, emits updates via `EvtSource`, buffers trace bytes in `ResizableArrayBuffer`, and is returned by websocket targets. Risks/study notes: `create()` calls `session.start(traceConfig)` without awaiting it, so startup failure becomes an internal async state transition; `getBufferUsagePct()` does not guard against zero total buffer size; `snapshot()` only works when the original config provided `uniqueSessionName`.
