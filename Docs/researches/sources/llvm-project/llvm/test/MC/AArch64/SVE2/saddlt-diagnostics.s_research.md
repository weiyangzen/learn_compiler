# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlt-diagnostics.s`
Purpose: negative tests for `saddlt`, rejecting illegal same-width forms and use after `movprfx`. Integration role is validator coverage for signed add-long top-half. Study note: rules are shared with `saddlb`, differing only in which input half is consumed.
