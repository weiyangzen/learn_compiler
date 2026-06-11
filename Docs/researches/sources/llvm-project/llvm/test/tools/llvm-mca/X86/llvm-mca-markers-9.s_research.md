# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-9.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/llvm-mca-markers-9.s`
Purpose: valid nested named regions `outer` and `inner`. `outer` analyzes three instructions (`lea`, `imul`, `lea`), while `inner` analyzes only the middle `imul`; both reports include resource pressure, proving correct nested inclusion and per-region isolation. Risk: region numbering/order is fixed by the checks.
