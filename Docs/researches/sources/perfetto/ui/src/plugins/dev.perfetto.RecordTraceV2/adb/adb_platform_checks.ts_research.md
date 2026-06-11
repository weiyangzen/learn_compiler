# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_platform_checks.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_platform_checks.ts`
- Purpose: common Android-target preflight checks shared across ADB transports.
- Important symbols: async generator `checkAndroidTarget()`, checks for SDK level, `traced` process presence, traced service version/state.
- Dependencies/integration: depends on `AdbDevice.shell()` and `getAdbTracingServiceState()`, yields `PreflightCheck` objects consumed by recording UI.
- Risks/study notes: API level parsing assumes `getprop` output is numeric; `if (svcStatus === undefined)` is dead-looking because the function returns `Result`, not `undefined`.
