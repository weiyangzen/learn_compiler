# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqsub-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqsub-diagnostics.s`
Negative predicated destructive test for `sqsub`, checking destination/source identity, width consistency, and restricted merging predicates. It is the subtract analogue of `sqadd-diagnostics.s` and protects parser-side operand invariants.
