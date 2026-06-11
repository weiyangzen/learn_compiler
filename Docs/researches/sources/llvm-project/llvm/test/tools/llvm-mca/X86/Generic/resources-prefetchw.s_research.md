# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-prefetchw.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-prefetchw.s`
Purpose: tiny regression for `prefetch` and `prefetchw`. Important expectation is that both are modeled identically as `1 uOp / 5 cyc / 0.50 RT`, marked `MayLoad` and `MayStore`, with only SBPort23 pressure. Integration role: ensures prefetch hints are treated as memory-affecting but lightweight/non-side-effecting operations in the generic tables. Risk: since the two mnemonics currently share the same model, any future differentiation will require synchronized check changes.
