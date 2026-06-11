# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/mops-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/mops-instructions.s`
This is a combinatorial corpus for the MOPS memory-copy/set family, covering large grids of `cpy*` and `set*` mnemonics with suffixes like `t`, `n`, `wn`, `rn`, `rt`, and combinations thereof. The important syntax theme is destructive writeback on multiple operands (`[x0]!`, `[x1]!`, `x2!`) plus edge cases using `xzr`, which makes it ideal for assembler/parser validation of a dense, easily-broken ISA extension. Its integration role is extension coverage rather than semantic checking; biggest risks are hand-maintenance errors and the absence of embedded expectations despite the very large surface area.
