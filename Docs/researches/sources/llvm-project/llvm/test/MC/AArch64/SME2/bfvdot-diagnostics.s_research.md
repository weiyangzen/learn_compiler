# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfvdot-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfvdot-diagnostics.s`
Negative validation for `bfvdot` under `+sme2`. The file captures operand rules for `za.s` destination tiles, `w8..w11` selectors, offset range `[0,7]`, mandatory `vgx2` grouping, 2-vector aligned lists, and lane range `[0,3]` for the indexed BF16 source. Integration role is to lock the parser for this vector-dot-product form. Risk is hidden semantic asymmetry: unlike other BF16 indexed forms, lane range is `[0,3]`, so generic lane validators would be wrong here.
