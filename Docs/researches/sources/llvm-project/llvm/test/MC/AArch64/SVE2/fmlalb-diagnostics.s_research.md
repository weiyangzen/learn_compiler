# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalb-diagnostics.s`
Purpose: negative tests for `fmlalb`, covering indexed-lane register restrictions, lane bounds, invalid widths for both vector and indexed forms, and the ban on following predicated `movprfx`. Integration role is semantic validation for mixed vector/lane FP multiply-accumulate syntax. Risk is that index-validation diagnostics are very exact and sensitive to matcher ordering. Study note: `z7.h[n]` is the highest legal lane-source register here; `z8.h[0]` is rejected outright.
