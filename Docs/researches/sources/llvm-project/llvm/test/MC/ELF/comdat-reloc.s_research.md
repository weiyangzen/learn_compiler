# Research: sources/llvm-project/llvm/test/MC/ELF/comdat-reloc.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/comdat-reloc.s`
Checks that a relocation section associated with a COMDAT member (`.rela.text.world`) is itself marked `SHF_GROUP` and listed in the group descriptor. It validates ELF group propagation to companion relocation sections.
