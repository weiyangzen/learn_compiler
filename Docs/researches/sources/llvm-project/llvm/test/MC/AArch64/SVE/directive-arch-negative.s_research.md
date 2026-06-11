# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch-negative.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch-negative.s`
Directive-level negative test proving `.arch armv9-a+nosve` also disables `sve2`, so an SVE2 instruction still errors after `nosve`. This is configuration-surface coverage rather than instruction coverage, and it matters for feature implication rules in the assembler state machine.
