# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_device.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_device.ts`
- Purpose: ADB-over-WebSocket transport implementing `AdbDevice` for both Perfetto `websocket_bridge` and WDP per-stream sockets.
- Important symbols: `AdbWebsocketMode`, `connect()/connectToTransport()`, `createStream()`, `connected`, `close()`.
- Dependencies/integration: uses `AsyncWebsocket`, `adbCmdAndWait()`, `WebSocketStream`, `WdpWebSocketStream`, and is the core transport for WebSocket/WDP targets.
- Risks/study notes: one transport socket tracks connectivity, but every stream creates a new websocket; stream list is only appended/closed, not pruned on individual remote close events here.
