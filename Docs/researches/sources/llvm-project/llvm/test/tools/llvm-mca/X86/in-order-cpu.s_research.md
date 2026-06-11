# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/in-order-cpu.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/in-order-cpu.s`
Purpose: sanity check for an in-order X86 model (`atom`). A single `movsbw %al, %di` must still produce coherent summary, instruction info, resource naming, and dual-port pressure. Integration role: exercises MCA on a non-OOO backend.
