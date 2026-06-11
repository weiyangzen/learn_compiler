# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-clzero.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-clzero.s`
Purpose: validates the AMD `clzero` instruction in llvm-mca. Important expected attributes are `1 uOp / 5 cyc / 0.50 RT`, side-effecting, with no explicit load/store flags but SBPort23 pressure. Integration role: guards support for a non-mainstream system instruction in the generic X86 instruction tables. Risk: without operands or surrounding context, the test is purely about modeled metadata and port usage.
