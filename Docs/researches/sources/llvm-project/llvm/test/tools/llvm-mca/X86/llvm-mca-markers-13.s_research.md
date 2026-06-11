# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-13.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-13.s`
Purpose: tests `# LLVM-MCA-LATENCY 100` followed later by bare `# LLVM-MCA-LATENCY` reset. The artificial latency applies to `add (%eax), %eax`, then the reset restores default behavior before `mov %eax, (%ebx)`, producing 1004 total cycles over 10 iterations. Integration role: directive-scoped latency override state.
