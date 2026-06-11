# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-7.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-7.s`
Purpose: invalid extra anonymous `END` after a named region was already closed. The error again targets the missing anonymous region, proving closed named regions do not satisfy anonymous end directives. Risk: parser state bugs would surface here.
