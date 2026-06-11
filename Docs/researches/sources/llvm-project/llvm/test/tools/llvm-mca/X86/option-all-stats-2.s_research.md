# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/option-all-stats-2.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/option-all-stats-2.s`
Purpose: precedence test for `-all-stats` versus `-dispatch-stats`. Even when `-dispatch-stats=false` is passed, `-all-stats` must still force the dispatch-stall and dispatch-logic sections. Integration role: option-merging semantics.
