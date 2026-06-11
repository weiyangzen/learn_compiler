# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_call_boundary.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_call_boundary.s`
Purpose: boundary-case test for multi-iteration RVC call relaxation. `main/f` and `g/h` are arranged so `tail` instructions only fit into `c.j` after earlier relaxations shrink the layout. Integration role: catches fixed-point iteration bugs in the relaxer.
