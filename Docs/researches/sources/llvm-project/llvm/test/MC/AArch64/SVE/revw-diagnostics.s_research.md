# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/revw-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revw-diagnostics.s`
Negative `revw` coverage; it rejects `p8/m` and illegal widths `.b/.h/.s`, leaving `.d` as the only valid class. It primarily documents the width lattice for the word-reversal variant.
