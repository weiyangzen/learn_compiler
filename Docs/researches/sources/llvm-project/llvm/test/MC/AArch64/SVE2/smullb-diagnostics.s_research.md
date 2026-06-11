# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullb-diagnostics.s`
Negative test for `smullb`, covering invalid indexed registers, indexed lane ranges, illegal widening widths, and `movprfx` incompatibility. This is assembler-only validation for the bottom-half signed widening multiply path, and it is intentionally diagnostic-text sensitive.
