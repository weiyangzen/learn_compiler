# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_device.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_device.ts`
- Purpose: transport-agnostic abstract ADB device base class exposing stream creation and a convenience `shell()` helper.
- Important symbols: abstract `createStream()`, `close()`, concrete `shell()` using `ResizableArrayBuffer`, `defer()`, `utf8Decode()`.
- Dependencies/integration: shared by WebUSB and WebSocket/Web Device Proxy ADB implementations; all higher-level tracing code depends on this abstraction.
- Risks/study notes: `shell()` waits only for stream close, so misbehaving commands that never close will hang.
