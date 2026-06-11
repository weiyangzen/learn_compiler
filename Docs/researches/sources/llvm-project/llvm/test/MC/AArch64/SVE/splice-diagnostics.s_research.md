# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/splice-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/splice-diagnostics.s`
Negative coverage for `splice`; it rejects untied destination/source operands, mismatched element widths, restricted-predicate misuse, and predicated-`movprfx` predecessor hazards. This is a good study file for the special predicate syntax without `/m` or `/z`.
