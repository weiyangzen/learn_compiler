# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/connection.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/connection.ts`
Purpose: connection UI and transport orchestration for USB ADB, websocket bridge, web device proxy, and direct Linux `traced` websocket targets. Important symbols are `ConnectionPage`, `ConnectionResult`, `ConnectionMethod`, helper `parseLinuxWsUrl()`, and the transport-specific connect methods. Dependencies are broad: Mithril widgets, WebUSB/WebSocket helpers, popup approval flow, WDP schema validation, and `TracedWebsocketTarget` preflight checks. Integration role: emits a connected device/target to `Memscope` plugin, which then constructs a `LiveSession`. Risks/study notes: hardcoded local endpoints (`ws://127.0.0.1:8037/adb`, `ws://127.0.0.1:9167/...`) are integration-critical. `connectWebsocket()` uses `using sock = ...` and disposes after device enumeration, while per-device connection creates a new websocket device later; that split is intentional.
