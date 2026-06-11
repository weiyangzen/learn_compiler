# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/punpklo-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/punpklo-diagnostics.s`
Negative diagnostic twin for `punpklo`; it validates the same invalid width failures as `punpkhi-diagnostics.s`. Integration role is operand-class enforcement for the low-half unpack variant; risk is missing broader malformed-register cases.
