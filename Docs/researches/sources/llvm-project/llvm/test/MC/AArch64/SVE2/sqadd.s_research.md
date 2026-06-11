# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqadd.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqadd.s`
Positive regression for `sqadd` across widths, with legal destructive predicated forms and compatible `movprfx` sequencing. This file is a good reference for the standard SVE2 predicated destructive binary-op test pattern: assembly bytes, feature gate, objdump decode, and non-SVE2 unknown fallback.
