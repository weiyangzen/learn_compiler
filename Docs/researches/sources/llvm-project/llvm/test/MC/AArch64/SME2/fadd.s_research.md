# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fadd.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fadd.s`
Positive coverage for ZA slice `fadd`, spanning `.d` forms gated by `+sme-f64f64` and `.s` forms gated by plain `+sme2`, each with `vgx2` and `vgx4` grouped lists. The file is effectively two opcode matrices in one, sharing the same MC/disassembly round-trip structure. Important configuration detail: `CHECK-ERROR` on `.d` cases explicitly mentions both `sme2` and `sme-f64f64`. Risk is mixed feature semantics in one file, which can obscure whether a failure belongs to the generic or extended path.
