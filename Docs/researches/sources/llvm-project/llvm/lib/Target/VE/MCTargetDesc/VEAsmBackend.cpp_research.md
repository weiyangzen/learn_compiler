# Research: sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEAsmBackend.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEAsmBackend.cpp`
- Purpose: applies VE fixups, exposes fixup metadata, writes NOP padding, and constructs the ELF object writer.
- Important symbols/config: `adjustFixupValue`, `getFixupKindNumBytes`, `VEAsmBackend::getFixupKindInfo`, `applyFixup`, `writeNopData`, `ELFVEAsmBackend::createObjectTargetWriter`.
- Dependencies/integration: consumes `VEFixupKinds`, `VEMCTargetDesc`, MC assembler backend APIs, and `createVEELFObjectWriter`.
- Risks: fixup application is relocation-critical. TLS-related fixups force `IsResolved = false`; endian-aware byte patching assumes little-endian VE encoding.
- Study notes: good place to trace how symbolic operands become concrete bytes plus relocations.
