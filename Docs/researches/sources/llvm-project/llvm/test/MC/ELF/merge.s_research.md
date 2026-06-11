# Research: sources/llvm-project/llvm/test/MC/ELF/merge.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/merge.s`
Checks relocation choice for symbols in mergeable sections: zero-offset references may collapse to section symbols, non-zero offsets should keep symbol-based relocations where needed. It is a nuanced test of relocation canonicalization in `SHF_MERGE` sections.
