# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kTargetMachine.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kTargetMachine.h`
Declares `M68kTargetMachine` with owned object-file lowering, default subtarget, and a mutable per-function subtarget cache. It exposes `createPassConfig`, `createMachineFunctionInfo`, and `getObjFileLowering`, binding target-wide configuration into LLVM’s generic codegen pipeline. The architecture is standard LLVM, but note that both a default `Subtarget` and `SubtargetMap` coexist.
