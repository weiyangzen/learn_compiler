# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fvdot-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fvdot-diagnostics.s`
This is negative coverage for `fvdot`, checking selector register bounds, selector offset bounds, strict `vgx2` grouping, vector-list validity, mandatory `za.s` matrix suffix, and lane bounds `[0,3]` for halfword indexed sources. The file shows that `fvdot` accepts fewer group shapes than many other SME2 instructions. It is important for preventing the parser from accidentally reusing more permissive list rules from nearby tile-vector instructions.
