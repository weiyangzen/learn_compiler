# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_reloc_add.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_reloc_add.s`
Purpose: tests additive/subtractive relocations into fixed-width data fields on RISC-V. `named_data` stores `.L1 - .L0` in 64/32/16/8-bit slots plus an `R_RISCV_SUB6` adjustment, and `main` references the symbol to keep the section live. Risk: small but important for relocation composition outside instructions.
