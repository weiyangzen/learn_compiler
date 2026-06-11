# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_stream.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_stream.ts`
- Purpose: per-service ADB stream abstraction on top of `AdbWebusbDevice`.
- Important symbols: state machine `CONNECTED | CLOSING | CLOSED`, `write()`, `close()`, `notifyClose()`.
- Dependencies/integration: created and driven by `AdbWebusbDevice`, exposes the generic `ByteStream` API.
- Risks/study notes: writes after close are silently ignored; correct close signaling depends on transport callbacks invoking `notifyClose()`.
