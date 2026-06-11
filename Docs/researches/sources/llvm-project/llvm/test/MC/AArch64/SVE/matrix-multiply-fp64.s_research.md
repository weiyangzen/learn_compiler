# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-fp64.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-fp64.s`
Purpose: positive coverage for `fmmla .d`, `ld1ro*` scalar-broadcast loads, and 128-bit-lane interleave/zip/unzip/transposes (`zip1/2`, `uzp1/2`, `trn1/2`) under `+f64mm`. Important symbols/configuration are immediate boundary cases, list/plain-operand aliases for `ld1ro*`, and required error text `f64mm sve or sme` for the 128-bit shuffle ops. Study note: this file shows that `f64mm` extends both arithmetic and data-movement syntax, not just FMMLA.
