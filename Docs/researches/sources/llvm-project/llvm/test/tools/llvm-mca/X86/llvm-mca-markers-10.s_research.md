# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-10.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-10.s`
Purpose: overlapping named regions `upper` and `lower` with distinct bounds. MCA must emit two separate code-region reports with the correct instruction subsets and different resource-pressure distributions, proving named-region stacking/slicing works even when regions overlap. Risk: output order and membership are brittle.
