# Research: sources/llvm-project/llvm/test/MC/ARM/seh-epilog-packing.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/seh-epilog-packing.s`
Positive SEH test for when epilogues can be packed and/or share prologue opcode suffixes. Functions `func1`-`func3` and `notshared1`/`notpacked2`/`notpacked3` differentiate shared, packed, non-shared, and non-packed cases through instruction ordering, tailcalls, conditionality, and location in function. This is a high-value integration test for Windows unwind compression heuristics.
