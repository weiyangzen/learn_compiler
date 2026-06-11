# Research: sources/llvm-project/llvm/lib/Target/VE/AsmParser/VEAsmParser.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/AsmParser/VEAsmParser.cpp`
- Purpose: parses VE assembly syntax into `MCInst` plus target-specific operands, mnemonics, directives, and relocatable expressions.
- Important symbols/config: `VEAsmParser`, `VEOperand`, register remap tables (`I32Regs`, `F32Regs`, `F128Regs`, `VM512Regs`, `MISCRegs`), mnemonic splitters `parseCC`/`parseRD`/`splitMnemonic`, memory parsers `parseMEMOperand`/`parseMEMAsOperand`, relocation-aware `parseExpression`, and operand-class morphing in `validateTargetOperandClass`.
- Dependencies/integration: integrates generated matcher code (`VEGenAsmMatcher.inc`), `VEMCAsmInfo` specifiers, `TargetRegistry` parser registration, and VE condition/rounding-code helpers.
- Risks: operand parsing is complex and syntax-sensitive, especially memory forms and case-insensitive register handling. The parser uses lexer unlex/backtracking in a few places, so malformed-token edge cases are worth testing.
- Study notes: key file for VE textual ISA surface. Focus on how it normalizes overloaded register names and encodes special relocations like `@hi/@lo/...`.
