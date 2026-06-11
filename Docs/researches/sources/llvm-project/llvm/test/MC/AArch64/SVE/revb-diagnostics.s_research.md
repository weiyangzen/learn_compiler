# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/revb-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revb-diagnostics.s`
Negative test for `revb`; it enforces restricted predicates (`p0..p7`) and rejects illegal `.b` element width for the operation. This documents that byte-reversal only starts at `.h` and above in predicated form.
