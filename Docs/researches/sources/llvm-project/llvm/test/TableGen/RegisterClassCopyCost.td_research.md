# Research: sources/llvm-project/llvm/test/TableGen/RegisterClassCopyCost.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterClassCopyCost.td`
Purpose: tests `CopyCost` validation and saturation. Important symbols are `GPR32` and `SPECIAL_CLASS`; dependency is register-info generation. Integration role: verifies valid 8-bit storage in emitted MC register classes, saturation of `-1` to `255`, and rejection of `256`. Risk/study note: a small but ABI-relevant metadata constraint.
