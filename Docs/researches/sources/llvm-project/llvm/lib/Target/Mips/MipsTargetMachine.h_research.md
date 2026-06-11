# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsTargetMachine.h

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetMachine.h`
- Purpose: declares `MipsTargetMachine` and endian-specific subclasses.
- Important symbols/config: stores ABI, object-file lowering, current/default subtargets, and a mutable `SubtargetMap`; exposes `getSubtargetImpl`, `resetSubtarget`, `createPassConfig`, `createMachineFunctionInfo`, and `isNoopAddrSpaceCast`.
- Dependencies/integration: base object used throughout LLVM target registration and codegen; `MipsSubtarget` lifetime and per-function specialization are managed here.
- Risks/study notes: the class keeps both a “current” `Subtarget` pointer and cached subtargets, so code reading should distinguish global default behavior from per-function overrides.
