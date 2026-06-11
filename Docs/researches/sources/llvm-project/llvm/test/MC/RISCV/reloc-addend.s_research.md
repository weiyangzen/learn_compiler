# Research: sources/llvm-project/llvm/test/MC/RISCV/reloc-addend.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/reloc-addend.s`
Small ELF relocation-addend test for `.quad (function+128)-.Ltmp0`. The important result is paired `R_RISCV_ADD64` and `R_RISCV_SUB64` relocations with the `0x80` addend preserved, which documents how LLVM decomposes address-difference expressions in 64-bit data.
