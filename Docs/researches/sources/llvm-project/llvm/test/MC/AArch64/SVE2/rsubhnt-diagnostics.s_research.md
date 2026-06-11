# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnt-diagnostics.s`
Purpose: negative semantic validation for `rsubhnt`, mirroring `rsubhnb-diagnostics.s`. Integration role is validator coverage for the top-half subtract-narrow form. Study note: as with the add family, the diagnostic file mostly exists to pin matcher behavior rather than document new operand rules.
