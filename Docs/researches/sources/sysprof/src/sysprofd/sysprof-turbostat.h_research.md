# Research: sources/sysprof/src/sysprofd/sysprof-turbostat.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/sysprof-turbostat.h`
- Purpose: public daemon-internal API for turbostat sampling.
- Important symbols/configuration: opaque `SysprofTurbostat`, sample struct with core/cpu and four watt fields, lifecycle/sample functions, autoptr cleanup.
- Dependencies/integration: callback-based API lets the RAPL profiler receive batches of parsed samples.
- Risks/study notes: callback type is generic `GFunc`, so callers need to know the actual payload contract (`GArray*` of `SysprofTurbostatSample`).
