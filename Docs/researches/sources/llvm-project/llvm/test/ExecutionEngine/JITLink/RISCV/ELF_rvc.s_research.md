# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_rvc.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_rvc.s`
Purpose: direct encoding test for compressed branch and jump relocations. `test_rvc_branch` and `test_rvc_jump` contain forward and backward `c.beqz/c.bnez/c.j` cases, and the checks assert exact 16-bit encodings after relocation.
