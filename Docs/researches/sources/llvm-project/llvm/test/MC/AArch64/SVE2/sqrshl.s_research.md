# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshl.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshl.s`
Positive regression for `sqrshl` predicated destructive forms across widths, plus legal `movprfx` adjacency. It validates encoding bytes, SVE2/SME gating, and disassembly formatting; study note is its close structural relationship to `sqshl.s`, minus immediate forms.
