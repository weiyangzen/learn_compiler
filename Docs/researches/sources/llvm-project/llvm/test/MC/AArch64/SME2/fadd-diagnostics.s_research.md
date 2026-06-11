# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fadd-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fadd-diagnostics.s`
Negative tests for ZA slice `fadd` under `+sme2,+sme-f64f64`. They encode common constraints: immediate range `[0,7]`, select register range `w8..w11`, correct list sizes/alignment for `vgx2` and `vgx4`, and separate coverage for `.d` and `.s` matrix/list types. Integration role is validator coverage for both generic SME2 single-precision and extension-gated double-precision forms. Study note: the presence of `.d` cases reveals that only double-precision needs `+sme-f64f64`, while `.s` remains under plain SME2 in the positive file.
