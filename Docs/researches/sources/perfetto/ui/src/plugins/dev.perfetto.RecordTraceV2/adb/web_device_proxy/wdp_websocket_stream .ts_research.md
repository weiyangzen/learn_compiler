# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_websocket_stream .ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_websocket_stream .ts`
- Purpose: byte-stream adapter for per-device WDP websockets, handling both binary frames and legacy Windows JSON/base64 frames.
- Important symbols: `WdpWebSocketStream`, inline Zod schema `{response: string}`, `connected`, `write()`, `close()`.
- Dependencies/integration: used by `AdbWebsocketDevice` when mode is `WEB_DEVICE_PROXY`.
- Risks/study notes: `safeParse()` result is not checked before `assertExists(parsed.data)`, so malformed JSON frames become assertion failures; the manifest path includes a suspicious embedded space before `.ts`.
