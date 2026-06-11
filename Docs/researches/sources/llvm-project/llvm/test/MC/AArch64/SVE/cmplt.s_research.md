# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplt.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplt.s`
Positive test for signed `cmplt`; same-width register forms canonicalize to `cmpgt` with swapped operands, while `.d` mixed-width and immediate forms stay `cmplt`. Study notes: this file clearly separates alias-only behavior from genuinely distinct encodings.
