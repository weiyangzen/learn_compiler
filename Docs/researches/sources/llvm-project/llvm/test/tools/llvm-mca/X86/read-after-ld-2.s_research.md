# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/read-after-ld-2.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/read-after-ld-2.s`
Purpose: steady-state throughput test for a loop-carried block from the Ithemal paper. The key instruction is `vpaddd (%r8), %ymm0, %ymm0`, surrounded by scalar loop-control ops; the checks compare total cycles, total uOps, timelines, and wait statistics on Haswell/Broadwell/Skylake versus Zen1/Zen2. Important study note: Zen2 collapsing from 500 to 400 total uOps is the headline backend difference.
