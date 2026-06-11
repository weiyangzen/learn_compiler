# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt.s`
Purpose: positive coverage for generic `pmullt` widening byte->halfword and word->doubleword forms. It uses the usual SVE2/SME gating and unknown fallback matrix. Integration role is opcode regression coverage for the top-half sibling of `pmullb`. Study note: the file’s small size reflects that width legality is the main semantic dimension.
