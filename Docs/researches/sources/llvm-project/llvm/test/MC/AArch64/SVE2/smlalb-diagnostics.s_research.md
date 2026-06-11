# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalb-diagnostics.s`
Negative `llvm-mc`/`FileCheck` coverage for `smlalb` operand validation under `-triple=aarch64 -mattr=+sve2`. It checks bad indexed source registers (`z8`/`z16`), lane bounds (`h[0..7]`, `s[0..3]`), illegal widening element combinations, and predicated `movprfx` hazards; this ties directly to the AArch64 MC diagnostic path and is brittle to exact error text and operand-range policy changes.
