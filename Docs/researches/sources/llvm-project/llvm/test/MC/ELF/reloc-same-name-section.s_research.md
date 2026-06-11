# Research: sources/llvm-project/llvm/test/MC/ELF/reloc-same-name-section.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/reloc-same-name-section.s`
Checks that relocations can distinguish between two separate sections both named `.foo`, one COMDAT and one ordinary. This matters because relocation symbol resolution must use section identity, not just name.
