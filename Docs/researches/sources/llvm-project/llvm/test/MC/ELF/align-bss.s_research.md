# Research: sources/llvm-project/llvm/test/MC/ELF/align-bss.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/align-bss.s`
Validates local common symbol emission into `.bss`: `.local foo` plus `.comm foo,2048,16` must create a `SHT_NOBITS` section with `Size: 2048` and `AddressAlignment: 16`. It exercises ELF section synthesis in `llvm-mc`; the main risk is brittleness around section offset/alignment policy, but it is a clean study case for how `.comm` drives `.bss` layout.
