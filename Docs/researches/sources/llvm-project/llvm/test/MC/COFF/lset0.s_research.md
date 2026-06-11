# Research: sources/llvm-project/llvm/test/MC/COFF/lset0.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/lset0.s`
Purpose: checks visibility of absolute symbol assignments and that non-global aliases stay local. Important symbols are `not_global = 123`, `global = 456`, `Llocal = 789`; integration is COFF symbol export policy for assignment-created symbols, with risk around temporary/local naming rules.
