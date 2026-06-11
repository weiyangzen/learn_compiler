# Research: sources/llvm-project/llvm/test/MC/ELF/alias-to-local.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/alias-to-local.s`
Purpose: verifies a global alias to a local COMDAT symbol still yields relocations against the global alias name. Important symbols are local `bar` in `.data.bar,...,zed,comdat` and global `zed = bar`; integration is alias-plus-COMDAT interaction, with risk around relocating against the local section symbol instead of exported alias `zed`.
