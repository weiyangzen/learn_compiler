# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfdot-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfdot-diagnostics.s`
Negative tests for `bfdot`, covering invalid tuple lengths/alignment for `vgx2` and `vgx4`, restricted single-vector registers (`z0.h..z15.h`), selector register range `[w8,w11]`, selector immediates `[0,7]`, required matrix suffix `.s`, and lane range `[0,3]`. This is strong parser-shape coverage, but it is tightly coupled to exact diagnostic wording and the distinction between scalar, indexed, and tuple RHS forms.
