# Research: sources/llvm-project/llvm/test/MC/COFF/weak-name.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/weak-name.s`
Purpose: checks naming heuristics for synthesized weak default symbols, preferring regular or absolute symbols over COMDAT ones when available. Important controls are `case=0/1/2` and expected names `.weak.weaksym.default.*`; integration is symbol naming/pick-a-representative logic, with risk around unstable or low-quality synthetic names.
