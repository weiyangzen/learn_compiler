# Research: sources/llvm-project/llvm/test/MC/ELF/ARM/clang-section.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/ARM/clang-section.s`
Purpose: large integration test that symbols and functions land in the intended ELF sections across custom text/data/bss/rodata placement. Important symbols are `foo`, `goo`, `hoo`, globals `a`..`p`, locals `_ZL1g`, `_ZZ3gooE7lstat_h`, and many `.section`/`.type` directives; integration is ARM ELF section/symbol assignment, with risk around implicit current-section carryover and local/static objects inheriting the wrong custom section.
