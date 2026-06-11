# Research: sources/llvm-project/llvm/test/MC/X86/relax-offset.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/relax-offset.s`
Purpose: checks section sizes when `.skip after-before` references a label in another section and another section contains a jump back. Important symbols: `.text1/.text2`, `before`, `after`, `.Lint80_keep_stack`. Integration role: validates fragment size computation before relaxation across sections; risk is wrong `.skip` length due to unresolved cross-section offsets.
