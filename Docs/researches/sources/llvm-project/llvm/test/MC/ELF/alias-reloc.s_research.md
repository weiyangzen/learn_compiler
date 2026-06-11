# Research: sources/llvm-project/llvm/test/MC/ELF/alias-reloc.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/alias-reloc.s`
Purpose: checks relocations target alias names rather than canonical symbols when the alias is the operand spelling, including weak alias data. Important symbols are `foo/bar`, weak `foo2/bar2`, `call bar@PLT`, and `.quad bar2`; integration is alias-aware relocation symbol selection, with risk around rewriting to the aliasee and losing user-visible symbol identity.
