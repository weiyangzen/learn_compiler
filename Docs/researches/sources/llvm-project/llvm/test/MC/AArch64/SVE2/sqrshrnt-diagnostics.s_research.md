# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnt-diagnostics.s`
Diagnostic companion for `sqrshrnt`, covering the same immediate ranges, invalid element widths, and `movprfx` hazard as `sqrshrnb-diagnostics.s`. The only semantic difference is top-half destination selection, so the file mainly guards opcode-specific acceptance.
