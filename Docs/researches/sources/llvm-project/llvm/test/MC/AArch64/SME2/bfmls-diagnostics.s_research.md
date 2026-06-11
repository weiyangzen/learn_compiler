# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmls-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmls-diagnostics.s`
Negative tests for `bfmls` with `+sme-b16b16`, focused on parser/validator diagnostics rather than encodings. Important constraints made explicit are vector-list cardinality/alignment, restricted source register range (`z0.h..z15.h`) for indexed/single-vector forms, `w8..w11` tile select registers, immediate range `[0,7]`, matrix suffix `.h`, and lane range `[0,7]`. Integration role is to lock exact diagnostic wording and line association through `FileCheck`. Risk is brittle wording dependence: parser improvements can require mass updates even if semantics are unchanged.
