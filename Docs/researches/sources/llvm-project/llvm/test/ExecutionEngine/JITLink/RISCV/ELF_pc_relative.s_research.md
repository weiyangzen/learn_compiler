# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_pc_relative.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_pc_relative.s`
Purpose: validates `R_RISCV_32_PCREL` written into data in a text section. The `.reloc foo, R_RISCV_32_PCREL, foo+4` on function `foo` should produce the literal `0x4`, making this a minimal PC-relative data fixup test.
