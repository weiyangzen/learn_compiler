# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaAsmPrinter.h

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaAsmPrinter.h`
- Declares the Xtensa-specific `AsmPrinter` subclass and the backend-facing lowering surface from `MachineOperand`/`MachineInstr` to MC.
- Key API: `emitInstruction`, `emitConstantPool`, `emitMachineConstantPoolValue`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `LowerSymbolOperand`, `lowerOperand`, `lowerToMCInst`.
- Dependencies: inherits LLVM `AsmPrinter`; stores `MCSubtargetInfo` pointer from `TargetMachine`.
- Integration role: public contract used by target registration (`LLVMInitializeXtensaAsmPrinter`) and by generic asm-printing infrastructure.
- Risk/study note: `STI` is stored but unused in the visible implementation, suggesting either future feature gating or dead state.
