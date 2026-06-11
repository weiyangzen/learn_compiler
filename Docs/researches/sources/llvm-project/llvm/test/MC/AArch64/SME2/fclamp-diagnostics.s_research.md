# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fclamp-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fclamp-diagnostics.s`
Negative tests for `fclamp` under `+sme2`. They focus on grouped-list shape and alignment across 2-register and 4-register forms, plus element-width consistency between grouped destination vectors and the two scalar/vector clamp operands. Integration role is parser/validator protection for a grouped-Z-register floating-point instruction rather than a ZA-tile instruction. Risk is that “matching element type” and “invalid element width” cases overlap conceptually, so diagnosis ordering matters.
