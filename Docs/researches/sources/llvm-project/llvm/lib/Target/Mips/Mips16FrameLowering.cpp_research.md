# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16FrameLowering.cpp

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16FrameLowering.cpp`
- Purpose: Mips16-specific frame lowering implementation for prologue/epilogue emission and callee-save policy.
- Important symbols/configuration: `emitPrologue`, `emitEpilogue`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`, `hasReservedCallFrame`, `determineCalleeSaves`; uses `Mips16InstrInfo::makeFrame/restoreFrame`; FP uses `S0` as frame pointer copy.
- Dependencies: depends on `Mips16InstrInfo`, `MipsRegisterInfo`, `MipsSubtarget`, `CFIInstBuilder`, and `MachineFrameInfo`.
- Integration role: translates generic frame info into Mips16 save/restore instructions and DWARF CFI updates; deliberately suppresses generic callee-save spill/restore because the compressed `save`/`restore` instructions cover that work.
- Risks: comments and code assume Mips16-specific save/restore semantics; epilogue comment assumes stack size multiple of 8 but there is no local check; `determineCalleeSaves` forces `S2` save based on reserved-reg state, which is easy to overlook when debugging hard-float behavior.
- Study notes: pair this with `Mips16InstrInfo.cpp` because the real stack adjustment instruction selection lives there.
