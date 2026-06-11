# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-xsave.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-xsave.s`
Purpose: Znver4 coverage for XSAVE-family/system state instructions. It verifies that `xgetbv`, `xrstor`, `xrstors`, `xsave`, and `xsetbv` are all modeled as heavyweight `100/100/25` side-effecting instructions, with load/store flags on the memory forms and identical ALU-only resource pressure in the report. Risk: this is tightly coupled to the current fallback modeling of privileged/state-management instructions.
