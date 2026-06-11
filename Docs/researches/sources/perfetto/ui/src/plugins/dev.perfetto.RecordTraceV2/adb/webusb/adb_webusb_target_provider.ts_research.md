# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_target_provider.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_target_provider.ts`
- Purpose: provider for paired/pairable WebUSB Android devices.
- Important symbols: `adbKeyMgr`, `pairNewTarget()`, `refreshTargets()`, navigator USB connect/disconnect listeners.
- Dependencies/integration: uses `navigator.usb`, `ADB_DEVICE_FILTER`, `getAdbWebUsbInterface()`, `AdbWebusbTarget`, `EvtSource`.
- Risks/study notes: only previously paired devices appear in `getDevices()`; typos like `triggerOnTrgetsChanged` are cosmetic but indicate lightly-polished codepaths.
