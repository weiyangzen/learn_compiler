# Research: sources/llvm-project/llvm/test/MC/COFF/invalid-scl.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/invalid-scl.s`
Purpose: negative test that `.scl` cannot appear outside a `.def/.endef` symbol-definition block. Integration is parser context checking; risk is misplaced storage-class state leaking into later symbols.
