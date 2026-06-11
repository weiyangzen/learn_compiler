# Research: sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCAsmInfo.h

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCAsmInfo.h`
- Purpose: declares VE ELF asm-info class, VE specifier enum, and `getFixupKind`.
- Important symbols/config: `VE::Specifier` includes `S_REFLONG`, `S_HI32`, `S_LO32`, PC-relative, GOT, GOTOFF, PLT, TLS GD, and TPOFF variants.
- Dependencies/integration: used across parser/emitter/object-writer code to tag symbolic expressions.
- Risks: specifier numeric stability matters because it sits on `MCSymbolRefExpr::FirstTargetSpecifier`.
- Study notes: compact ABI-facing declaration for VE relocation expression kinds.
