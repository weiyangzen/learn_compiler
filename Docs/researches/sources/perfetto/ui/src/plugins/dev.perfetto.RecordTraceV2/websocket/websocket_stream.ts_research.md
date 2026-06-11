# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/websocket/websocket_stream.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/websocket/websocket_stream.ts`
Purpose: adapts a raw `WebSocket` into the plugin’s `ByteStream` abstraction. Important symbols: `WebSocketStream`, `connected`, `write()`, and `close()`. Dependencies/integration: used by `TracingProtocol` after `AsyncWebsocket.release()`. Risks/study notes: `write()` simply calls `sock.send()` and does not model backpressure or `bufferedAmount`.
