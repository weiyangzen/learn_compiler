# Research: sources/sysprof/src/sysprofd/ipc-rapl-profiler.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/ipc-rapl-profiler.h`
- Purpose: type declaration for the RAPL profiler D-Bus skeleton implementation.
- Important symbols/configuration: `IPC_TYPE_RAPL_PROFILER`, final type declaration, `ipc_rapl_profiler_new()`.
- Dependencies/integration: derives from generated `IpcProfilerSkeleton`.
- Risks/study notes: header is thin; all behavior lives in the `.c` file and generated D-Bus code.
