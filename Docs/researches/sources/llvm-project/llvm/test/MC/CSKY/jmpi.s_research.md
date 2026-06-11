# Research: sources/llvm-project/llvm/test/MC/CSKY/jmpi.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/jmpi.s`
Purpose: tests `jmpi` lowering through an address literal in `.text`. Important pattern is `jmpi LABEL` becoming a branch over an embedded `.word` plus `R_CKCORE_ADDR32 .text`; integration is pseudo-instruction expansion and relocation generation.
