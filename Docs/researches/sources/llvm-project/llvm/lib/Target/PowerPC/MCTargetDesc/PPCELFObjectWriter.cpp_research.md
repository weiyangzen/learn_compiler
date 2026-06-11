# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCELFObjectWriter.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCELFObjectWriter.cpp`
- Purpose: maps PowerPC fixups and specifiers onto ELF relocation types and decides when relocations must stay symbol-based.
- Important symbols: `PPCELFObjectWriter`, `getRelocType`, `needsRelocateWithSymbol`, and `createPPCELFObjectWriter`.
- Dependencies: PowerPC fixup/specifier enums, ELF relocation constants, `MCValue`, `MCSymbolELF`, and `reportError`.
- Integration: this is the ELF-specific half of object emission, encoding the large relocation matrix for branches, half16 forms, DS/DQ forms, TLS/GOT/TOC variants, PC-relative 34-bit forms, and raw data relocations.
- Risks: the switch matrix is large and sparse; unsupported combinations report errors at assembly time. A lot of behavior is 64-bit-only or relies on PowerPC-specific ELF conventions such as repurposing DS relocations for aligned GOT offsets.
- Study notes: TLS specifiers proactively retag the referenced symbol as `STT_TLS`, which is easy to miss but important for correct ELF symbol semantics.
