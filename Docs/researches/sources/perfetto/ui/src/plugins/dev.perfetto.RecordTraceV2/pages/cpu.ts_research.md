# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/cpu.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/cpu.ts`
- Purpose: CPU-focused probes for coarse usage polling, scheduling detail, CPU frequency/idle, and syscall tracing.
- Important symbols/config: `PROC_POLL_DS`, `cpuUsage()`, `sched()`, `cpuFreq()`, `syscalls()`, dependencies on advanced probes.
- Dependencies/integration: uses protobuf `SysStatsConfig` enums, `Slider`, `TraceConfigBuilder`, and shared advanced probe IDs.
- Risks/study notes: scheduling and syscall probes are pure ftrace-event enablers; `cpuUsage()` and `cpuFreq()` both mutate the same `linux.sys_stats` datasource config.
