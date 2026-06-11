# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-2.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-2.s`
Purpose: checks that an `# LLVM-MCA-END` can terminate the current anonymous region containing preceding code. Only the first `add` is analyzed, and the later instruction is outside the reported region. Integration role: implicit anonymous region behavior.
