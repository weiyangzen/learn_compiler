# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincd-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincd-diagnostics.s`
Negative `sqincd` coverage; it mirrors `sqdecd-diagnostics.s` for increment-by-dword forms, including vector hazards after predicated `movprfx`. Study note: the diagnostics show that vector form legality depends on the mnemonic’s width suffix.
