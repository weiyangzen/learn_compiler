# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_utils.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_utils.ts`
- Purpose: WebUSB ADB interface discovery and stable device-key construction.
- Important symbols/config: `ADB_DEVICE_FILTER`, `AdbUsbInterface`, `usbDeviceToStr()`, `getAdbWebUsbInterface()`.
- Dependencies/integration: shared by WebUSB provider/target/device.
- Risks/study notes: requires `serialNumber`; interface matching is strict on class/subclass/protocol and bulk in/out endpoints.
