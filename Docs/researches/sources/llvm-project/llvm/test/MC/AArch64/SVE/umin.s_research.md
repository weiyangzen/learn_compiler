# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/umin.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umin.s`
Positive regression for `umin` immediate `.b` and predicated vector-vector forms across all widths, with exact bytes, legal `movprfx` pairings, and repeated immediate cases similar to `umax.s`. Integration role is the unsigned-min half of the pair, guarding both immediate pretty-printing and predicated arithmetic encoding.
