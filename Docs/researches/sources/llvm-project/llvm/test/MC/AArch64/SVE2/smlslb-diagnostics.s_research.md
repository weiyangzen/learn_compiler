# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslb-diagnostics.s`
Diagnostic coverage for `smlslb`, focused on the subtract-long bottom-half form. The file verifies invalid indexed registers, out-of-range lanes, bad widening element widths, and predicated `movprfx` restrictions; risks are mostly maintenance churn in diagnostic phrasing or operand-class rules.
