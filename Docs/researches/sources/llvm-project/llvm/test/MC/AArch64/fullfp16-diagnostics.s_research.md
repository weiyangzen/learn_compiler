# Research: sources/llvm-project/llvm/test/MC/AArch64/fullfp16-diagnostics.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/fullfp16-diagnostics.s`
Purpose: operand-validation diagnostics for half-precision vector-by-element FP ops when only `+neon` is enabled. Important symbols are `fmla/fmls/fmul/fmulx` in vector and scalar forms with illegal lane selections; integration is operand matcher logic, and the risk is accepting architecturally invalid lane encodings even before feature gating.
