# Research: sources/llvm-project/llvm/lib/Target/VE/VEMachineFunctionInfo.cpp

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEMachineFunctionInfo.cpp`
- Purpose: out-of-line implementation for VE per-function machine info anchor and cloning.
- Important symbols/configuration: `anchor()` provides a vtable anchor; `clone` delegates to `DestMF.cloneInfo<VEMachineFunctionInfo>(*this)`.
- Dependencies/integration: paired with `VEMachineFunctionInfo.h`; used by `VETargetMachine::createMachineFunctionInfo`.
- Risks/study notes: no custom deep-copy logic beyond `cloneInfo`, so any future pointer-owning fields would need explicit audit.
