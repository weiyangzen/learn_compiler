# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_device.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_device.ts`
- Purpose: full ADB-over-WebUSB transport, including connection/auth handshake, stream lifecycle, RX loop, TX queueing, and raw ADB framing.
- Important symbols/config: version constants, `connect()`, `createStream()`, `streamWrite()/streamClose()`, `usbRxLoop()`, `recvMsg()/send()`, auth flow with `AUTH TOKEN/SIGNATURE/PUBKEY`.
- Dependencies/integration: depends on `AdbKeyManager`, `adb_msg.ts`, `AdbWebusbStream`, WebUSB interface discovery helpers, modal UI for authorization prompt.
- Risks/study notes: complex state machine; queued stale ADB frames are explicitly tolerated; TX queue matching by local/remote stream IDs is critical; async failures in RX loop disconnect the device globally.
