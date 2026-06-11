# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-6.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-6.s`
Purpose: malformed nesting test with named `BEGIN foo`, named `BEGIN bar`, then anonymous `END`. The parser must reject the end marker and explain that there is no active anonymous region. Integration role: distinction between named and anonymous region stacks.
