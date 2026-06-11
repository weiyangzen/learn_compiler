# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/scheduler-queue-usage.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/scheduler-queue-usage.s`
Purpose: validates `-scheduler-stats` across many CPU families. It checks the generic issued-uOps histogram plus model-specific scheduler resource tables and capacities, including the special `No scheduler resources used.` output for `slm`. Integration role: exposes scheduler-buffer metadata from each backend model.
