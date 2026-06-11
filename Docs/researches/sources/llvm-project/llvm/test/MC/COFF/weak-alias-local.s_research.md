# Research: sources/llvm-project/llvm/test/MC/COFF/weak-alias-local.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/weak-alias-local.s`
Purpose: minimal regression that a weak alias to a local data symbol creates an external default target. Important symbols are local `b`, weak `a`, and `.weak.a.default`; integration is the same weak-default synthesis path, targeted at local data.
