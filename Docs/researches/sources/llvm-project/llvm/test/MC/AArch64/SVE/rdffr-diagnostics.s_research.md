# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffr-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffr-diagnostics.s`
Negative test for `rdffr`; it rejects `.h/.s/.d` predicate destinations, showing that only `.b` destinations are legal. The file pins operand-width diagnostics for the first-fault register read; risk is that no malformed predicated two-operand form is checked here.
