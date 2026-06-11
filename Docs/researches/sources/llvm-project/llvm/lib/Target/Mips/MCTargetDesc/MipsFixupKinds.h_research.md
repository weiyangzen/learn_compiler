# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsFixupKinds.h

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsFixupKinds.h`
- Enumerates all MIPS target-specific `MCFixupKind` values.
- Coverage includes base data fixups, branch/jump fixups, HI/LO/HIGHER/HIGHEST, GOT/TLS families, GP-relative compound fixups, microMIPS PC-relative variants, subtraction fixups, and JALR relocations.
- Integration role: canonical enum shared by code emitter, asm backend, asm info specifier mapping, and object writer relocation selection.
- Risk: the order is contractually tied to `MCFixupKindInfo` tables in `MipsAsmBackend.cpp`; reordering or inserting without synchronized updates will break encoding.
- Study note: comments on each enumerator describe the intended ELF relocation mapping and are the quickest reference for relocation coverage.
