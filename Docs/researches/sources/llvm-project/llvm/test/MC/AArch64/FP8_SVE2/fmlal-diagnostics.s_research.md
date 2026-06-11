# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlal-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlal-diagnostics.s`
Negative parser coverage for `fmlalb` and `fmlalt` under `+ssve-fp8fma`. It checks indexed-register range limits, lane bounds `0..15`, required `.h <- .b,.b` typing, and the special rejection after predicated `movprfx`. Integration role is validating that the fused-multiply-accumulate family obeys both operand rules and movprfx hazard policy; study note: the indexed and grouped spellings share the same width rules.
