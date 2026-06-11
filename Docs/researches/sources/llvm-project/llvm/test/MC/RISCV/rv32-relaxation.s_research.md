# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32-relaxation.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-relaxation.s`
rv32+C relaxation regression for branches and jumps across near, far-branch, and far-jump distances in both directions. It compares fixed assembled instructions against relocatable relaxed output, with relocation classes `R_RISCV_RVC_BRANCH`, `R_RISCV_BRANCH`, `R_RISCV_RVC_JUMP`, and `R_RISCV_JAL`; this is the standard reference for range-based branch/jump rewriting.
