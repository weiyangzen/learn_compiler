# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_abs_reloc.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_abs_reloc.s`
Purpose: verifies RISC-V absolute HI20/LO12 relocation pairs against an external symbol. `test_abs_rel` uses `lui` plus `lw/sw %lo(external_data)`, and checks validate split absolute-address materialization.
