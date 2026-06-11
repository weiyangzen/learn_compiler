# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-4.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-4.s`
Purpose: confirms empty named regions are ignored. The `Empty` region has only a comment and should not be reported; `NotEmpty` contains one `add` and produces the only code-region report. Integration role: empty-region filtering.
