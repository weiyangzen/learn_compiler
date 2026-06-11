# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwt-diagnostics.s`
Purpose: negative tests for `saddwt`, rejecting illegal same-width forms and use after `movprfx`. Integration role is validator coverage for the top-half add-wide variant. Study note: as elsewhere, bottom/top semantics share the same width legality.
