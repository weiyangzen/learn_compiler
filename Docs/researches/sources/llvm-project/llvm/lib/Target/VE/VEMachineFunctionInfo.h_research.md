# Research: sources/llvm-project/llvm/lib/Target/VE/VEMachineFunctionInfo.h

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEMachineFunctionInfo.h`
- Purpose: declares VE-specific `MachineFunctionInfo` state.
- Important symbols/configuration: fields are `GlobalBaseReg`, `VarArgsFrameOffset`, and `IsLeafProc`; exposes getters/setters plus `clone`; constructors initialize varargs offset to `0` and leaf flag to `false`.
- Dependencies/integration: included by target-machine creation and any VE passes needing per-function ABI/codegen state.
- Risks/study notes: `GlobalBaseReg` is default-initialized only via `Register`’s default state; this header shows the data model but not where fields are populated, so downstream users must be checked before changing semantics.
