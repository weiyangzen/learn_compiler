# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/read-advance-2.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/read-advance-2.s`
Purpose: integer counterpart of read-advance using implicit-operand `imull`. The memory-form `imull (%rdi)` is checked to begin once the load is available even though the instruction still has implicit register reads, producing a timeline where execution starts earlier than a naive dependency model would suggest. Integration role is folded-load + implicit-operand coverage; risk is subtle because only timeline and wait columns expose the intended behavior.
