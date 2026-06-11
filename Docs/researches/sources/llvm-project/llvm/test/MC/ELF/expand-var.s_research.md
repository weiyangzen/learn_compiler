# Research: sources/llvm-project/llvm/test/MC/ELF/expand-var.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/expand-var.s`
Tests symbol-variable expansion and weak aliasing inside relocation expressions, showing a weak alias `d` still drives a relocation while arithmetic-only aliases like `d2` resolve absolutely. It is a focused look at symbol assignment propagation.
