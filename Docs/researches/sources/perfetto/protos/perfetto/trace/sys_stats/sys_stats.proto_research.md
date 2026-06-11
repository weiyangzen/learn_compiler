# Research: sources/perfetto/protos/perfetto/trace/sys_stats/sys_stats.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/sys_stats/sys_stats.proto`
Purpose: large umbrella schema for Linux system counters from `/proc` and `/sys`. Important symbols: `MeminfoValue`, `VmstatValue`, `CpuTimes`, IRQ/softirq counts, `DevfreqValue`, `BuddyInfo`, `DiskStat`, `PsiSample`, `ThermalZone`, `CpuIdleState`, `SlabInfo`, and `collection_end_timestamp`. Dependency: imports `sys_stats_counters.proto` enums. Integration role: `TracePacket.sys_stats`. Risks/study: units vary by field family, many counters are config-gated, and some lists are per-resource tables rather than time-series scalars.
