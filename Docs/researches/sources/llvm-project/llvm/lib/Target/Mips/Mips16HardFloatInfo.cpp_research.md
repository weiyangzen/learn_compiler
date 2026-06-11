# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16HardFloatInfo.cpp

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16HardFloatInfo.cpp`
- Purpose: defines a small lookup table for predefined runtime/helper function FP signatures used by Mips16 hard-float support.
- Important symbols/configuration: `PredefinedFuncs[]` and `findFuncSignature`.
- Dependencies: tied to `Mips16HardFloatInfo.h`; uses plain `strcmp`.
- Integration role: lets lowering/stub generation recognize known libc/compiler-rt style helper names without reconstructing signatures from IR prototypes alone.
- Risks: linear search is fine at current size but entirely manual; table incompleteness directly means missed stub/saveS2 decisions.
- Study notes: treat this as an exceptions list for runtime functions the rest of the hard-float machinery special-cases.
