# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1b-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1b-diagnostics.s`
Purpose: extensive negative coverage for `ld1b` gather/load variants. Important checks enforce `mul vl` index range `[-8,7]`, restricted predicates, valid single-register vector lists, scalar+scalar address syntax (`x0..x30` without shift), scalar+vector address syntax and required extend kinds, vector+immediate range `[0,31]`, and MOVPRFX incompatibility. Integration role: documents the full parser surface for byte loads with widening/gather addressing forms. Risks/study notes: this is one of the densest parser files in the subset and a key reference for SVE memory addressing diagnostics.
