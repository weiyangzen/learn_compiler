# Research: sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEELFObjectWriter.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEELFObjectWriter.cpp`
- Purpose: maps VE fixups/specifiers to ELF relocation types and indicates when relocations must stay symbol-based.
- Important symbols/config: `VEELFObjectWriter::getRelocType`, `needsRelocateWithSymbol`, constructor sets `ELF::EM_VE` and addend relocations.
- Dependencies/integration: depends on `MCSpecifierExpr`, `VEMCAsmInfo` specifiers, VE fixup enums, and ELF relocation constants.
- Risks: highly ABI-sensitive. It mutates TLS symbol type to `STT_TLS` for certain specifiers and emits errors for unsupported PC-relative/data-width combinations.
- Study notes: this is the authoritative relocation mapping for VE ELF output.
