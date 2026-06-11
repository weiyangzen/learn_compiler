# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalb-diagnostics.s`
Purpose: negative tests for `sabalb`, rejecting same-width forms rather than widened accumulations and banning use after predicated `movprfx`. Integration role is validator coverage for signed absolute-difference accumulate long, bottom-half. Study note: the legal result width is always one step wider than the inputs.
