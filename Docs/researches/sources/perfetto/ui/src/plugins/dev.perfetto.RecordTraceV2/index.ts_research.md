# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/index.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/index.ts`
- Purpose: plugin entrypoint for Record Trace V2: settings, route/sidebar registration, recording manager lazy construction, provider/page registration.
- Important symbols: plugin id, `recordingMgr` singleton, traced-socket setting, `getRecordingManager()`, disconnect command.
- Dependencies/integration: wires together ADB WebUSB/WebSocket/WDP, Chrome extension, traced-over-websocket, and all record subpages.
- Risks/study notes: explicitly acknowledges global-state coupling via `setTracedSocket()`; `recordingMgr` is exposed on `window` for debugging.
