# Research: sources/llvm-project/llvm/test/MC/COFF/invalid-def.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/invalid-def.s`
Purpose: negative parser test for nested or unterminated `.def` blocks. Important directives are three consecutive `.def`s without `.endef`; integration is assembler state management, with risk being silent symbol-definition corruption if this state machine regresses.
