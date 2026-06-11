# Research: sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-pcreladdressing.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-pcreladdressing.s`
Purpose: covers `adr`, `adrp`, GOT-page, GOT-lo12, and literal GOT load relocations. Key relocation kinds are `ADR_PREL_LO21`, `ADR_PREL_PG_HI21`, `ADR_GOT_PAGE`, `LD64_GOT_LO12_NC`, and `GOT_LD_PREL19`; integration is PC-relative addressing lowering.
