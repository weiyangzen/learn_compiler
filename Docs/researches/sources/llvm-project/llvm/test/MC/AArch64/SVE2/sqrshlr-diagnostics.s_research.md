# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshlr-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshlr-diagnostics.s`
Negative coverage for `sqrshlr`, with the same destructive-register, width-match, and predicate restrictions as `sqrshl-diagnostics.s`. The file exists to keep the “rounding right” variant from drifting in parser behavior.
