# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabdlb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabdlb-diagnostics.s`
Purpose: negative tests for `sabdlb`, rejecting same-width forms and use after `movprfx`. Integration role is validator coverage for signed absolute-difference long, bottom-half, without accumulation. Study note: this is the non-accumulating counterpart to `sabalb`.
