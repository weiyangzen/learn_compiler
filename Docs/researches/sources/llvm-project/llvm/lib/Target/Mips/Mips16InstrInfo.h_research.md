# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16InstrInfo.h

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16InstrInfo.h`
- Purpose: declaration of the Mips16 `InstrInfo` specialization.
- Important symbols/configuration: public APIs for register copy, stack spill/reload, frame construction/restoration, stack adjustment, immediate materialization, branch inversion, and immediate validation; static helper `validSpImm8`.
- Dependencies: inherits from `MipsInstrInfo`, owns `Mips16RegisterInfo RI`.
- Integration role: exposes the Mips16-specific instruction utility layer consumed by frame lowering, lowering, and post-RA codegen.
- Risks: header advertises many backend-specific helpers, so opcode/operand convention changes must stay synchronized with clients; some semantics such as `loadImmediate` replacement register behavior are subtle and only fully documented in comments.
- Study notes: pair each declaration with its implementation in the `.cpp`; the most important cross-file consumers in this subset are `Mips16FrameLowering.cpp` and `Mips16ISelLowering.cpp`.
