# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-fp-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-fp-diagnostics.s`
Purpose: negative coverage for two extra-feature SVE groups: `fmmla` under `+f32mm/+f64mm`, and `ld1ro{b,h,w,d}` scalar-broadcast loads. It validates matched element widths, immediate range/multiplicity `[-256,224] step 32`, restricted predicates, and required scalar-index shifts per data width. Study note: this file is a compact spec for feature-extended SVE load and matrix-multiply operand rules.
