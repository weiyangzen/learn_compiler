# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/no-sched-model.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/no-sched-model.s`
Purpose: failure path for a recognized CPU without instruction scheduling data. `i586` on this triple must emit `unable to find instruction-level scheduling information...`. Integration role: distinguishes missing sched model from invalid CPU name.
