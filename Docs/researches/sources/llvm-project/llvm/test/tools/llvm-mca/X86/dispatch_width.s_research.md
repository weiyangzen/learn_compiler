# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/dispatch_width.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/dispatch_width.s`
Purpose: tests `-dispatch` override behavior on btver2. `-dispatch=0` preserves the model default width `2`, while `-dispatch=1` changes block throughput from `0.5` to `1.0` without altering total cycles for the 100-iteration single-uOp block. Integration role: front-end dispatch throttling, not sched-table data.
