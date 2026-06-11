# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_target_provider.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_target_provider.ts`
- Purpose: provider that discovers ADB devices through `websocket_bridge` and exposes them as targets.
- Important symbols/config: `wsHost = '127.0.0.1:8037'`, `refreshTargets()`, `listAdbdDevices()` via `host:devices-l`, `wsUrl` getter.
- Dependencies/integration: uses `AsyncWebsocket`, `adbCmdAndWait()`, `EvtSource`, `websocketInstructions()`.
- Risks/study notes: parser expects `model:` in `host:devices-l` output and warns otherwise; provider refresh is pull-based via `listTargets()`, not event-driven from bridge.
