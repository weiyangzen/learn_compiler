# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZGOFFObjectWriter.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZGOFFObjectWriter.cpp`
Purpose: maps SystemZ MC fixups/specifiers to GOFF relocation types.

Important symbols/configuration: `SystemZGOFFObjectWriter::getRelocType` maps `S_RCon`, `S_VCon`, `S_QCon`, and default PC-relative/absolute `S_None` to GOFF relocation constants such as `Reloc_Type_RCon`, `Reloc_Type_RICon`, and `Reloc_Type_ACon`.

Dependencies/integration: depends on `SystemZMCTargetDesc.h`, `SystemZMCAsmInfo.h`, and GOFF object-writer support. This is the GOFF analogue of the ELF relocation mapper, but much smaller.

Risks: unsupported modifiers hit `llvm_unreachable`, so specifier coverage must match all GOFF-emitting assembler/code-emitter paths.

Study notes: compact but ABI-relevant; it shows GOFF relocation modeling is specifier-driven rather than fixup-kind-rich.
