# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/mls-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mls-diagnostics.s`
Purpose: negative tests for indexed `mls`, matching `mla-diagnostics.s` but for subtract-accumulate. It validates restricted source register ranges, lane bounds, and the ban on following predicated `movprfx`. Integration role is validator symmetry for the lane-indexed arithmetic family. Study note: the diagnostic wording is identical to `mla`, which is useful when checking consistency.
