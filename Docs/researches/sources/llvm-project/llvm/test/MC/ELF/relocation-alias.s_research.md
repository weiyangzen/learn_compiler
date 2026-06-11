# Research: sources/llvm-project/llvm/test/MC/ELF/relocation-alias.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/relocation-alias.s`
Tests relocation retargeting through symbol aliases: undefined aliases should redirect relocations to the real undefined symbol, defined global aliases remain symbol-based, and local aliases may still collapse to section relocations. This is subtle symbol-redirect logic with real downstream ABI consequences.
