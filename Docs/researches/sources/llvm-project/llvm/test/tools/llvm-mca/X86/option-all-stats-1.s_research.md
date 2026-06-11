# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/option-all-stats-1.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/option-all-stats-1.s`
Purpose: validates that `-all-stats` turns on all statistical report sections without changing the normal summary and resource tables. Important sections added are dispatch stalls, dispatch histogram, scheduler queue usage, retire/ROB stats, and register-file stats. Risk: report ordering and exact percentages are tightly coupled to the simulator.
