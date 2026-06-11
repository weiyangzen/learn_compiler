# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/chrome/chrome_extension_tracing_session.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/chrome/chrome_extension_tracing_session.ts`
- Purpose: tracing session state machine for the Chrome extension transport.
- Important symbols: `_state`, `logs`, `traceBuf`, `pendingBufferUsage`, `start()/stop()/cancel()`, `onExtensionMessage()`, unsupported `snapshot()`.
- Dependencies/integration: protobuf request/response structures, `ChromeExtensionTarget.invokeExtensionMethod()`, `ResizableArrayBuffer`.
- Risks/study notes: extension protocol quirks are documented inline; `EnableTracingResponse` immediately requests `ReadBuffers` and flips to `STOPPING`, so session semantics are extension-defined rather than generic Perfetto IPC.
