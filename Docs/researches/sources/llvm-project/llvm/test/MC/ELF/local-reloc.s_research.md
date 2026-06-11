# Research: sources/llvm-project/llvm/test/MC/ELF/local-reloc.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/local-reloc.s`
Checks that relocations against local symbols are represented using the containing section symbol rather than the local symbol itself. This matches one of LLVM’s relocation-normalization policies and differs from some gas behaviors.
