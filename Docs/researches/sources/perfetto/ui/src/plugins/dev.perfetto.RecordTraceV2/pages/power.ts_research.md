# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/power.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/power.ts`
Purpose: defines the `Power` page for battery/power rail counters and board voltage/frequency ftrace events. Important symbols: `powerRecordSection()`, `powerRails()`, `powerVoltages()`, and Android protobuf enum constants under `AndroidPowerConfig.BatteryCounters`. Dependencies/integration: `powerRails()` emits an `android.power` datasource config; `powerVoltages()` adds regulator/clock/suspend ftrace events. Risks/study notes: `powerRails()` hardcodes a small battery counter set; `powerVoltages()` depends entirely on kernel tracepoint availability and offers no user-configurable filtering.
