# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_align.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_align.s`
Purpose: checks `R_RISCV_ALIGN` handling without compressed instructions. `align4/8/16/32` rely on `.balign`, and the checks verify both final symbol placement and inserted 32-bit NOPs after call relaxation/layout. Integration role: linker relaxation plus padding policy.
