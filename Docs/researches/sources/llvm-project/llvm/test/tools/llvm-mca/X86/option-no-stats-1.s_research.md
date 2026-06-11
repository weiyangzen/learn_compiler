# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/option-no-stats-1.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/option-no-stats-1.s`
Purpose: verifies that `-all-stats=false` does not disable the extra analysis views brought in by `-all-views`. The file still expects summary, bottleneck analysis, resource pressure, timeline, and wait times, but no statistical sections. Integration role: clear separation of “views” from “stats.”
