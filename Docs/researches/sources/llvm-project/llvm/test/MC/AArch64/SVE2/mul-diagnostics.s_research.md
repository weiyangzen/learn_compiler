# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/mul-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mul-diagnostics.s`
Purpose: negative coverage for both vector-vector and lane-indexed `mul`. It checks restricted source-register ranges for indexed forms, lane bounds, invalid widths across scalar and indexed variants, and MOVPRFX hazards for both plain and indexed encodings. Integration role is broad operand-validation coverage for one of the more overloaded arithmetic mnemonics. Study note: this file is especially useful because it shows `.b` is allowed for vector-vector `mul` but not for indexed-lane `mul`.
