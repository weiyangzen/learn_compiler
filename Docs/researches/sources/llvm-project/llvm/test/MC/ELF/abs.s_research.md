# Research: sources/llvm-project/llvm/test/MC/ELF/abs.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/abs.s`
Purpose: checks that a zero-valued label difference alias becomes an ELF absolute symbol. Important symbol is `zed = .Lfoo - .Lbar`; integration is symbol classification for fully-resolved expressions.
