# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_branch.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_branch.s`
Purpose: tests `R_RISCV_BRANCH` encoding for positive and negative offsets. `test_branch` emits two `bge` instructions to synthetic external functions placed on either side of the site, which makes it a targeted branch-immediate sign/bitfield test.
