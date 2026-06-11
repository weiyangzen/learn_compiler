# Research: sources/llvm-project/llvm/test/MC/ELF/gnu-unique.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/gnu-unique.s`
Validates `@gnu_unique_object`: OSABI flips to GNU, symbol binding becomes `UNIQUE`, and relocations reference the symbol rather than the section. This is important ELF ABI behavior for unique globals.
