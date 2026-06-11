# Research: sources/llvm-project/llvm/lib/Target/VE/VERegisterInfo.h

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VERegisterInfo.h`
- Purpose: declares VE `TargetRegisterInfo` overrides.
- Important symbols/configuration: exposes callee-saved masks, reserved regs, pointer reg class, frame-index elimination, and frame register query; generated base class is `VEGenRegisterInfo`.
- Dependencies/integration: included by VE instruction/subtarget code; implementation lives in `VERegisterInfo.cpp`.
- Risks/study notes: interface is small, so most target-specific complexity is hidden in the implementation file.
