# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sel-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sel-diagnostics.s`
Negative test for `sel`; it rejects predicate operands that incorrectly carry element qualifiers (`p0.b`, `p0.q`) for both vector and predicate destinations, and checks `movprfx` unpredictability after `sel`. This captures the unusual rule that the controlling predicate is unqualified even when data operands are qualified.
