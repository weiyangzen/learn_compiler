# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16InstrInfo.cpp

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16InstrInfo.cpp`
- Purpose: Mips16 implementation of `TargetInstrInfo`, covering copies, stack loads/stores, frame save/restore helpers, pseudo expansion, branch analysis helpers, and large-immediate address materialization.
- Important symbols/configuration: `copyPhysReg`, `storeRegToStack`, `loadRegFromStack`, `expandPostRAPseudo`, `getOppositeBranchOpc`, `makeFrame`, `restoreFrame`, `adjustStackPtr`, `loadImmediate`, `validImmediate`, `AddiuSpImm`; helper `addSaveRestoreRegs`.
- Dependencies: relies on `Mips16RegisterInfo`, frame info, register scavenging, many concrete Mips16 opcodes (`Save16`, `RestoreX16`, `MoveR3216`, `LwConstant32`, etc.).
- Integration role: operational backend support for Mips16 code emission after instruction selection, especially stack frame management and branch/pseudo cleanup.
- Risks: `isLoadFromStackSlot`/`isStoreToStackSlot` are stubbed to always return 0, so stack-slot recognition optimizations are absent; large-immediate stack/address materialization is register-pressure sensitive and uses ad hoc save/restore of temporary registers; several paths `llvm_unreachable` on unsupported cases.
- Study notes: `makeFrame`/`restoreFrame` explain the compressed save/restore protocol used by `Mips16FrameLowering`; `loadImmediate` is the most intricate routine and worth tracing carefully.
