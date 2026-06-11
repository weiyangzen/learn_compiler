# Research: sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcELFObjectWriter.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcELFObjectWriter.cpp`
- Purpose: maps MC fixups and specifier expressions to ELF relocation types for SPARC objects.
- Important symbols: `SparcELFObjectWriter`, `getRelocType`, `needsRelocateWithSymbol`, `createSparcELFObjectWriter`.
- Dependencies/integration: cooperates with `SparcAsmBackend` and MC ELF object emission; sets ELF machine type based on 32-bit/V8+ vs V9 and marks TLS symbols as `STT_TLS` when TLS relocations are used.
- Risks: relocation selection is partly split between fixup kind and `MCSpecifierExpr`; PIC behavior for `fixup_sparc_call30` and `fixup_sparc_13` is implicit here; only GOT-related relocations are explicitly forced to relocate against symbols.
- Study notes: this is the definitive place for object-file relocation policy, especially TLS and PIC-sensitive call/data relocations.
