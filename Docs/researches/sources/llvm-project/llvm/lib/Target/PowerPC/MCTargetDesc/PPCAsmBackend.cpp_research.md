# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCAsmBackend.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCAsmBackend.cpp`
- Purpose: PowerPC MC assembler backend for fixup description, fixup application, relocation-forcing policy, nop emission, and object-writer selection for ELF/XCOFF.
- Important symbols: `adjustFixupValue`, `getFixupKindNumBytes`, `PPCAsmBackend`, `shouldForceRelocation`, `getFixupKindInfo`, `applyFixup`, `ELFPPCAsmBackend::getFixupKind`, and `createPPCAsmBackend`.
- Dependencies: PowerPC fixup enums, ELF/Mach-O/XCOFF symbol metadata, target triple, and object-writer factories.
- Integration: sits between encoded instructions and object emission. It decides how abstract fixups map into bitfields, when to emit relocations even for resolved expressions, and how to lay down nop padding.
- Risks: `applyFixup` ORs bytes into the existing encoding, so it assumes instruction fields are already zeroed where reloc bits go. The relocation-forcing logic is format-specific and subtle, especially around PPC64 local entry points and `@specifier` handling.
- Study notes: endianness affects fixup bit offsets, so the file carries separate `InfosBE`/`InfosLE` tables rather than trying to derive offsets algorithmically.
