# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_utils.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_utils.ts`
- Purpose: low-level ADB service command helper over the WebSocket transport.
- Important symbols: `adbCmdAndWait()`, ADB `OKAY`/`FAIL` header handling, hex-length decoding.
- Dependencies/integration: used by transport connection setup and target discovery.
- Risks/study notes: assumes string-framed websocket reads with exact lengths; malformed hex length fails via assertion.
