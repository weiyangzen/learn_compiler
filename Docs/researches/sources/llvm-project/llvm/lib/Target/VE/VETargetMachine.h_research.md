# Research: sources/llvm-project/llvm/lib/Target/VE/VETargetMachine.h

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VETargetMachine.h`
- Purpose: declares the VE `TargetMachine`.
- Important symbols/configuration: owns `TLOF`, a single `VESubtarget`, and `StrList`; overrides pass-config creation, object-file lowering, per-function-info creation, TTI creation, verifier-clean flag, and SjLj data size (`64`).
- Dependencies/integration: entry point object for VE backend registration and pass construction.
- Risks/study notes: `getSubtargetImpl(const Function&)` always returns the same `Subtarget`, so there is no per-function subtarget variation in this subset.
