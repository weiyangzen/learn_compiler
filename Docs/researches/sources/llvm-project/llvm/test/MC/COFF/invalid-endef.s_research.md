# Research: sources/llvm-project/llvm/test/MC/COFF/invalid-endef.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/invalid-endef.s`
Purpose: negative parser test for stray `.endef`. It depends only on `llvm-mc` diagnostics and guards the symbol-definition state machine against unmatched terminators.
