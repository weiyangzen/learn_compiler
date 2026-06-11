# Research: sources/llvm-project/llvm/test/MC/AArch64/constant-pool-sizes.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/constant-pool-sizes.s`
Purpose: validates constant-pool entry width/alignment chosen by `ldr reg, =expr`. Key cases are symbol and immediate loads for `w` vs `x` registers producing `.word` vs `.xword` at `.p2align 2|3`; integration is the pseudo-instruction expander, and the study note is width-driven pool layout.
