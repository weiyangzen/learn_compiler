# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchELFObjectWriter.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchELFObjectWriter.cpp`
- Purpose: maps LoongArch fixups/specifiers to ELF relocation types during object emission.
- Important symbols: `LoongArchELFObjectWriter`, `needsRelocateWithSymbol`, `getRelocType`, `createLoongArchELFObjectWriter`.
- Dependencies: ELF relocation constants, MC fixup kinds from `LoongArchFixupKinds.h`, MC symbol typing (`MCSymbolELF::setType`).
- Integration role: last MC-stage bridge from fixups to concrete `R_LARCH_*` relocations; also marks TLS symbols as `STT_TLS`.
- Risks: only a small fixup subset is handled directly here; unsupported data relocations report errors, and new fixup kinds require synchronized updates.
