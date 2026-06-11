# Research: sources/systemtap/runtime/runtime_defines.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/runtime_defines.h`
Defines runtime-wide constants and enums that do not depend on session variables, after selecting target-specific `runtime_defines.h`. Important configuration includes `MAXSTRINGLEN` (32-bit vs 64-bit), limits like `MAXACTION`, `MAXMAPENTRIES`, overload controls (`STP_OVERLOAD_*`, `STP_OVERLOAD`), and `enum stp_probe_type`. Integration role is shared compile-time contract between translator output and runtime; risks are pervasive macro overrides and behavior changes when overload limiting is suppressed.
