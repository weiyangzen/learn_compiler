# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcAsmPrinter.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcAsmPrinter.cpp`
- Purpose: lowers `MachineInstr` to MC-level assembly output, with SPARC-specific pseudo lowering, PIC/non-PIC GOT materialization, inline-asm operand printing, and 64-bit `.register` directives.
- Important symbols: `SparcAsmPrinter`, `LowerGETPCXAndEmitMCInsts`, `lowerOperand`, `lowerToMCInst`, `emitInstruction`, `emitFunctionBodyStart`, `PrintAsmOperand`, `PrintAsmMemoryOperand`.
- Dependencies/integration: uses `SparcInstPrinter`, `SparcTargetStreamer`, MC specifier expressions, `SparcSubtarget`, and predicate verifier `Sparc_MC::verifyInstructionPredicates`.
- Risks: `GETPCX` lowering is complex and code-model-dependent; PIC path relies on paired temp labels and `%pc22/%pc10` style relocations. Inline asm H/L register-pair printing requires even-numbered high registers and reports errors through `MCContext`.
- Study notes: special handling includes aligning certain atomic ops when `fixTN0011` is enabled, emitting bundle contents explicitly, and marking `%g2/%g3` scratch or `%g6/%g7` ignore in 64-bit functions when used.
