# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtn-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtn-diagnostics.s`
Purpose: negative coverage for signed saturating narrow convert `sqcvtn`. Symbols/config: checks source tuple must be exactly two consecutive `.s` vectors aligned on even register numbers, and destination must be `.h`. Deps/integration: tests tuple parsing and width rules for narrowing conversions. Risks/study: highlights that the source is a tuple operand, not a single vector.
