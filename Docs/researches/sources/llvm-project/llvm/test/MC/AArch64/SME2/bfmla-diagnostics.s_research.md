# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmla-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmla-diagnostics.s`
Negative diagnostics for `bfmla` with `+sme-b16b16`, covering illegal tuple sizes and alignments, restricted RHS registers (`z0.h..z15.h`), selector register range `[w8,w11]`, selector offsets `[0,7]`, required matrix suffix `.h`, and lane range `[0,7]`. This file is important because `bfmla` has several RHS shapes in the visible source (plain vector, indexed lane, tuple), and the test locks down failure modes for each.
