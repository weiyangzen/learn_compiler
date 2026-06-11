# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_jal.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_jal.s`
Purpose: single-relocation test for `R_RISCV_JAL`. `test_jal` jumps to `external_func`, and the check inspects the 20-bit J-type immediate field after fixup.
