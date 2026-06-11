# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16HardFloatInfo.h

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16HardFloatInfo.h`
- Purpose: shared type definitions for Mips16 hard-float signature classification.
- Important symbols/configuration: enums `FPReturnVariant`, `FPParamVariant`; structs `FuncSignature`, `FuncNameSignature`; declarations for `PredefinedFuncs` and `findFuncSignature`.
- Dependencies: consumed by Mips16 lowering and hard-float passes.
- Integration role: provides the compact ABI vocabulary used across IR-level hard-float helper logic.
- Risks: enum space only models a narrow set of ABI-relevant signatures; anything outside these predefined forms needs different handling elsewhere.
- Study notes: read this before `Mips16HardFloat.cpp` and `Mips16ISelLowering.cpp` to decode the helper/stub naming logic.
