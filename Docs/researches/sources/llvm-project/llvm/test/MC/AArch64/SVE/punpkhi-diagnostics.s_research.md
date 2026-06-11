# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/punpkhi-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/punpkhi-diagnostics.s`
Small negative test for `punpkhi`; it checks invalid predicate register width combinations such as destination `.b` and mismatched `.s/.h`. This documents that `punpkhi` expects a legal widening predicate register pair; risk is low but coverage is intentionally narrow.
