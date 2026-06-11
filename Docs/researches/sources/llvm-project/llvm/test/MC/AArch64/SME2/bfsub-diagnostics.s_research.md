# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfsub-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfsub-diagnostics.s`
Negative tests for `bfsub` under `+sme-b16b16`. Visible constraints are `w8..w11` select registers, immediate offset range `[0,7]`, legal `vgx2`/`vgx4` vector-list shapes, and `.h` matrix suffix requirements. Integration-wise, it protects the parser for a simpler ZA-update instruction that takes only a matrix slice and one grouped vector list. Study note: because operands are simpler than `bfmls*`, the diagnostics isolate list-shape and matrix-suffix validation clearly.
