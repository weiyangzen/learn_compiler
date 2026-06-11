# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fsub-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fsub-diagnostics.s`
This diagnostics file targets `fsub` tile-vector forms and checks immediate range `[0,7]`, valid selector register range `[w8,w11]`, and vector-list size/alignment rules for `vgx2`/`vgx4`. It explicitly distinguishes “invalid number of vectors” from the more descriptive alignment/type errors. Its integration role is to protect the operand decoder for floating subtract tile operations, including `.d` forms that depend on `sme-f64f64`.
