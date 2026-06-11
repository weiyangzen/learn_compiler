# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilegt-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilegt-diagnostics.s`
Negative test for `whilegt`, mirroring `whilege-diagnostics.s`. It checks invalid scalar register combinations and invalid predicate syntax without a lane suffix.

Integration role: keeps AArch64 MC diagnostics stable for the `whilegt` parser. Risk: only parser-side failures are covered, not semantic edge cases beyond operand class checking.
