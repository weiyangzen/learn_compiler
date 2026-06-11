# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_target.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_target.ts`
- Purpose: `RecordingTarget` for Android tracing via local `websocket_bridge`.
- Important symbols: `AdbWebsocketTarget`, lazy `connectIfNeeded()`, preflight `WebSocket connection`, `startTracing()/disconnect()/getServiceState()`.
- Dependencies/integration: thin wrapper over `AdbWebsocketDevice` in `WEBSOCKET_BRIDGE` mode plus shared Android checks.
- Risks/study notes: disconnected state is inferred from lazy wrapper presence plus transport health; name/id come from discovery-time model/serial only.
