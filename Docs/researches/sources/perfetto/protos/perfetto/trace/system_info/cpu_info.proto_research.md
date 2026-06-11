# Research: sources/perfetto/protos/perfetto/trace/system_info/cpu_info.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/system_info/cpu_info.proto`
Purpose: captures CPU topology/identity metadata from procfs/sysfs. Important symbols: `CpuInfo`, `Cpu`, `ArmCpuIdentifier`, per-CPU available frequencies, `capacity`, and `features` bitmap. Integration role: `TracePacket.cpu_info`. Risks/study: `features` is only meaningful relative to an external allowlist header referenced in comments.
