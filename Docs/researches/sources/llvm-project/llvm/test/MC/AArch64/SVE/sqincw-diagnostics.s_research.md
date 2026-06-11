# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincw-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincw-diagnostics.s`
Negative `sqincw` coverage; it mirrors `sqdecw-diagnostics.s` for increment, including vector `.s` hazards after predicated `movprfx`. It keeps the parser rules symmetric across inc/dec forms.
