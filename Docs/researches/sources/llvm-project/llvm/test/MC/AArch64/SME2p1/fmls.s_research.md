# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmls.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmls.s`
Positive coverage for `fmls`, mirroring `fmla.s` across the same operand shapes and `vgx2`/`vgx4` forms. The integration role is to pin the distinct encoding patterns for subtracting fused operations while reusing the same assembler grammar. Risk is duplicated maintenance effort across `fmla.s` and `fmls.s`; a bug fixed in one test pattern could be missed in the other.
