# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslt-diagnostics.s`
Purpose: negative semantic validation for `fmlslt`, checking restricted lane-source register ranges, lane bounds, invalid widths, and illegal predicated `movprfx` sequencing. Integration role is validator coverage for the top-half subtract-long fused multiply variant. Risk is identical to the other indexed-lane FP multiply-accumulate tests: exact error-text coupling. Study note: this is the “top” counterpart to `fmlslb`.
