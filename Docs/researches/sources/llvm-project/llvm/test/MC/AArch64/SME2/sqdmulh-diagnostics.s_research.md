# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqdmulh-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqdmulh-diagnostics.s`
Purpose: extensive negative coverage for grouped `sqdmulh`.
Important symbols/configuration: validates vector-list size/alignment, restricted scalar vector register ranges (`z0..z15`), suffix mismatches, and tied-operand rules requiring source group equality with destination.
Dependencies/integration: exercises richer SME2 parser semantics than simple unary/narrowing ops, including tuple operands and tied-register constraints.
Risks/study notes: high diagnostic surface means parser refactors can break many strings; this file documents important semantic rules for 2-lane vs 4-lane group forms.
