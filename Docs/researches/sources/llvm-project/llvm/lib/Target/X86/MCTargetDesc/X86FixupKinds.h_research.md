# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86FixupKinds.h

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86FixupKinds.h`
- Purpose: declares X86-specific target fixup kinds beyond generic `MCFixup` kinds.
- Important symbols: `reloc_riprel_4byte` family, signed 4-byte relaxable/non-relaxable fixups, `_GLOBAL_OFFSET_TABLE_` fixup, `reloc_branch_4byte_pcrel`, and range markers `LastTargetFixupKind` / `NumTargetFixupKinds`.
- Integration role: these enums are consumed by the asm backend and ELF object writer to assign fixup metadata and final relocation types.
- Risks/study notes: the distinctions among relaxable, `movq_load`, `rex2`, and `evex` variants matter later for relocation selection and linker relaxation behavior; adding new relocation encodings requires synchronized updates across backend/object-writer code.
