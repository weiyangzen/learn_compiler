# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaAsmPrinter.cpp

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaAsmPrinter.cpp`
- Purpose: lowers Xtensa `MachineInstr`/constant-pool state into MC layer objects and GAS-style assembly output. Special-cases `BR_JT` into `JX`, and emits literal-pool entries via `XtensaTargetStreamer`.
- Important symbols: `emitInstruction`, `emitConstantPool`, `emitMachineConstantPoolEntry`, `LowerSymbolOperand`, `lowerOperand`, `lowerToMCInst`, `PrintAsmMemoryOperand`. `getModifierSpecifier` maps `XtensaCP::TPOFF` to MC symbol specifier.
- Dependencies: `XtensaInstPrinter`, `XtensaTargetStreamer`, `XtensaConstantPoolValue` hierarchy, `AsmPrinter` helpers like `GetCPISymbol`, `GetJTISymbol`, `lowerConstant`, `getSymbol`.
- Integration role: final backend emission step for codegen decisions made in lowering/branch relaxation/constant-pool construction. TLS and long-call constant-pool entries only become real assembly here.
- Risks: operand lowering assumes symbol offsets are non-negative; unknown operand kinds and bad CP modifiers are fatal; inline asm memory printing assumes `(base reg, imm)` operand pairs only; modifier handling rewrites symbol names by string concatenation, so naming consistency matters.
- Study notes: trace `LowerGlobalAddress`/`LowerJumpTable`/TLS lowering into `emitMachineConstantPoolValue`; note the literal section is selected from `SectionForGlobal(&F, TM)` rather than a dedicated literal section here.
