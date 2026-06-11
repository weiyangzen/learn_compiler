# Research: sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-ldrlit.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-ldrlit.s`
Purpose: checks literal-load relocations and their ILP32 variants. Important instructions are `ldr`, `ldrsw`, and `prfm` all mapping to `R_AARCH64_LD_PREL_LO19` or `R_AARCH64_P32_LD_PREL_LO19`; integration is width-independent literal relocation lowering.
