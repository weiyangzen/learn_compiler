# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsAsmPrinter.h

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsAsmPrinter.h`
- Purpose: declaration of the MIPS `AsmPrinter` subclass and its target-specific helpers.
- Important symbols: state members `Subtarget`, `MipsFI`, `MCP`, `InConstantPool`, `StubsNeeded`, and `MCInstLowering`; public overrides for function/file lifecycle, instruction emission, operand printing, constant pool emission, inline asm handling, jump tables, and debug-value emission.
- Integration role: this is the contract surface between generic LLVM asm printing and MIPS-specific lowering. It exposes helpers used internally for pseudo lowering, branch emission, FP stub generation, and XRay support.
- Risks/study notes: `emitConstantPool()` deliberately suppresses generic constant-pool emission when MIPS16 constant islands are in use, so understanding MIPS16 assembly output requires pairing this header with the custom `CONSTPOOL_ENTRY` handling in the `.cpp`. The `StubsNeeded` map and mode-specific helpers are the main MIPS-only extensions.
