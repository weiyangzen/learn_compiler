# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/cv_fpo_directive_no_segfault.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/cv_fpo_directive_no_segfault.s`
Purpose: parser robustness test for the `.cv_fpo_pushreg ebx` directive. The directive itself is not modeled; the contract is that MCA ignores it enough to analyze the four following `add` instructions and does not segfault. Study note: this is a pure “accept and continue” test.
