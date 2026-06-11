# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/memory.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/memory.ts`
Purpose: defines the `Memory` probe page and converts UI widget state into `TraceConfigBuilder` changes for heap profiling, heap dumps, `/proc/meminfo`, `/proc/vmstat`, high-frequency ftrace memory events, LMK tracing, and polled per-process stats. Important symbols: `memoryRecordSection()`, per-probe factories like `heapProfiling()`/`polledProcStats()`, shared constants `SYS_STAT_DS`, `SAMPLING_TIMES_MS`, `SMB_VALUES_KB`, and helper `extractCmdlinesAndPids()`. Dependencies/integration: uses widget classes, protobuf enums, and advanced-page constants like `ADV_PROC_ASSOC_PROBE_ID`/`PROC_STATS_DS_NAME`; several probes mutate shared datasource configs via `tc.addDataSource(...)`. Risks/study notes: shared configs are intentionally mutated in place, so ordering/dependencies matter; `polledProcStats()` assumes `processStatsConfig` was pre-created by the dependency; `extractCmdlinesAndPids()` uses `parseInt`, so partially numeric strings would be treated as PIDs.
