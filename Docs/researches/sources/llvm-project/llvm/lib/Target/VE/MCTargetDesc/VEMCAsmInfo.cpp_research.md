# Research: sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCAsmInfo.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCAsmInfo.cpp`
- Purpose: defines VE ELF assembly properties, `@specifier` names, specifier-to-fixup mapping, and relocatable evaluation/printing for VE-specific expressions.
- Important symbols/config: `atSpecifiers[]`, `VE::getFixupKind()`, `VEELFMCAsmInfo` constructor, `printSpecifierExpr`, `evaluateAsRelocatableImpl`.
- Dependencies/integration: bridges textual `@hi/@lo/@got_*` syntax to MC specifier expressions and fixups; used by parser, emitter, and assembler printing.
- Risks: specifier tables and fixup mapping must stay aligned with parser and object-writer relocation handling.
- Study notes: this file defines the VE relocation syntax surface seen in assembly.
