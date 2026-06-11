# Research: sources/llvm-project/llvm/test/MC/ELF/weak-diff.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/weak-diff.s`
Purpose: tests weak-symbol subtraction and relocation behavior, distinguishing resolvable weak differences from cases needing relocation on call. Important symbols are `f/g` and `f2/g2`; risk is folding expressions involving weak symbols too aggressively.
