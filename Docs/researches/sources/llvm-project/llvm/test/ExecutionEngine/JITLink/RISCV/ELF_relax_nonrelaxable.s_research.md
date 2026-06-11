# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_nonrelaxable.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_nonrelaxable.s`
Purpose: verifies offset adjustment for non-relaxable edges when earlier relaxable edges shrink the block. `nonrelaxable` holds a `beq` after a relaxable `call f`; the check ensures the branch still points at `nonrelaxable_target` after layout changes.
