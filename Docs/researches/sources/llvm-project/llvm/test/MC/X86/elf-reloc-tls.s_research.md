# Research: sources/llvm-project/llvm/test/MC/X86/elf-reloc-tls.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/elf-reloc-tls.s`
Purpose: broad ELF TLS relocation test spanning local-exec, initial-exec, and general-dynamic/local-dynamic forms. Important symbols/config: sections `.TPOFF`, `.GOTTPOFF`, `.GD`; relocations like `R_X86_64_GOTTPOFF`, `R_X86_64_CODE_4_GOTTPOFF`, `R_X86_64_CODE_6_GOTTPOFF`, `R_X86_64_TLSGD`, `R_X86_64_TLSLD`, `R_X86_64_DTPOFF32`; and `{nf}`-decorated forms. Integration role: validates relocation selection for multiple new instruction forms, not just classic `leaq foo@TLSGD(%rip)`; risk/study note: one of the more ABI-dense files in the set.
