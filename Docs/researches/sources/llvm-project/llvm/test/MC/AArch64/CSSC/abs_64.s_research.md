# Research: sources/llvm-project/llvm/test/MC/AArch64/CSSC/abs_64.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/abs_64.s`
Purpose: 64-bit counterpart to `abs_32.s`. Important cases are `abs x*, x*` and `xzr`. Dependencies/integration: same CSSC toolchain flow as the 32-bit file. Risks/study notes: compare encoding high bit differences against the 32-bit forms.
