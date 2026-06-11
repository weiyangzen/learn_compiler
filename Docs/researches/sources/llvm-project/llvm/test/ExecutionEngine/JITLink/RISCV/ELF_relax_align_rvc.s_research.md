# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_align_rvc.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_align_rvc.s`
Purpose: compressed-instruction variant of the alignment test. `main`, `align2/4/8/16` use `jump` that can relax to `c.j`, and the checks validate mixed 16-bit `c.nop` and 32-bit `nop` fill behavior under RVC/Zca.
