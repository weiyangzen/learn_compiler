# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMCInstLower.cpp

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMCInstLower.cpp`
Purpose: Lowers `MachineInstr`/`MachineOperand` into MC-layer `MCInst`/`MCOperand` objects for asm emission and object generation.

Important symbols/configuration:
- `getSpecifierForTFlags`: maps SystemZ target flags masked by `SystemZII::MO_SYMBOL_MODIFIER` to MC asm specifiers `S_None`, `S_GOT`, `S_INDNTPOFF`.
- `getExpr`: converts symbolic machine operands (`MBB`, global, external symbol, jump table, constant pool, block address) into `MCSymbolRefExpr`, adding constant offsets where applicable.
- `lowerOperand`: registers and immediates become direct `MCOperand`s; everything else goes through symbolic expression lowering.
- `lower`: copies opcode and all non-implicit operands into `MCInst`.

Dependencies/integration role:
- Sits between `SystemZAsmPrinter` and the MC layer.
- Depends on `SystemZMCAsmInfo` specifier enum and `SystemZAsmPrinter` symbol accessors.
- Essential for relocation semantics: GOT/TLS-like modifiers are represented here, not in generic asm printing.

Risks:
- `getSpecifierForTFlags` recognizes only the visible subset of modifiers; adding a new symbol modifier without extending this switch will hard-fail.
- Offsets are suppressed for `MBB` and jump table operands; this is intentional and target-format-sensitive.
- Implicit operands are dropped wholesale in `lower`, so any backend feature that requires them at MC level must encode them explicitly.

Study notes:
- Small but central file: most target asm/object bugs around symbol references or reloc variants eventually touch this logic.
- Compare with operand definitions in `SystemZOperands.td` to understand how symbolic operands reach this stage.
