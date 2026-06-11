# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relocation-specifier.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relocation-specifier.s`
Purpose: small ELF-symbol/reloc test showing that using TLS relocation specifiers produces TLS undefined symbols and a standard `.long local` relocation in `.rela.data`. Important symbols are `gd`, `ld`, `ie`, `le`, and `local`. Role: couples relocation-specifier parsing with symbol typing and readelf-visible output on both LA32 and LA64. Study note: it parallels `tls-symbols.s` but also checks a plain local data relocation.
