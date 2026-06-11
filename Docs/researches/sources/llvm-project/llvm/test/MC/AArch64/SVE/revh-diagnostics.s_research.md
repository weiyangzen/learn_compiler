# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/revh-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revh-diagnostics.s`
Negative `revh` test; it rejects restricted-predicate violations and illegal widths `.b` and `.h`, implying valid widths start at `.s`. Integration role is operand-width enforcement for the halfword-reversal variant.
