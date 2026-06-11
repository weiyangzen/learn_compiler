# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-3.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-3.s`
Purpose: open-ended named region test. `# LLVM-MCA-BEGIN foo` starts a region that runs to EOF, so only the trailing `add` is analyzed under region name `foo`. Risk: EOF-closing semantics are exact.
