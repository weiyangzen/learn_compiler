# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrnt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrnt-diagnostics.s`
Diagnostic companion for `sqshrnt`, checking the same immediate limits, invalid widths, and `movprfx` hazard as `sqshrnb-diagnostics.s`. It exists to separately guard the top-half narrowing selection.
