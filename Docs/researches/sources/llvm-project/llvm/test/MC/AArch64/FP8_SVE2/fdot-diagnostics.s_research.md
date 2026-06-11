# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fdot-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fdot-diagnostics.s`
Negative tests for FP8 dot-product forms `fdot` under `+ssve-fp8dot2,+ssve-fp8dot4`. It enforces legal indexed-register ranges, lane bounds (`0..7` for `.h`, `0..3` for `.s`), and correct element widths. This protects operand typing and lane validation more than backend codegen; study note: the indexed form encodes an extra constraint on which Z registers can carry the lane specifier.
