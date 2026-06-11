# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_target.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_target.ts`
- Purpose: `RecordingTarget` wrapper for a paired WebUSB Android device.
- Important symbols: `connectIfNeeded()`, `id` via `usbDeviceToStr()`, `name` from `USBDevice` metadata, shared tracing/session methods.
- Dependencies/integration: thin integration over `AdbWebusbDevice`, `AdbKeyManager`, shared Android target checks.
- Risks/study notes: `USBDevice` product/serial strings are used directly for display and identity.
