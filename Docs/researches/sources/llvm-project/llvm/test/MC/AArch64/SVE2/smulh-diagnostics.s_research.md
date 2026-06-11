# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smulh-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smulh-diagnostics.s`
Negative MC test for `smulh`, specifically illegal element-width pairings and incompatible `movprfx` sequencing. Unlike the widening lane-indexed families, this file is narrow: it targets element-width validation and the “replace `movprfx` with `mov`” diagnostic, so it is a focused parser guardrail.
