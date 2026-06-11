# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sshllt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sshllt-diagnostics.s`
Diagnostic companion for `sshllt`, checking the same zero-inclusive immediate ranges, invalid widening widths, and `movprfx` hazards as `sshllb-diagnostics.s`. It exists to keep top-half widening behavior distinct in the assembler tables.
