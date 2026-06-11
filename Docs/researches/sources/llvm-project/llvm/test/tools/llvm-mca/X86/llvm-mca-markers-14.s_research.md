# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-14.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-14.s`
Purpose: same latency directive, but without a reset. Both following instructions inherit the added latency, so total cycles rise to 1103. Study note: together with file 13, this defines persistence semantics for `LLVM-MCA-LATENCY`.
