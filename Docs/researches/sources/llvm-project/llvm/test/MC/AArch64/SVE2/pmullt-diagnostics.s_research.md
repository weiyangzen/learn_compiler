# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt-diagnostics.s`
Purpose: negative tests for generic `pmullt`, rejecting invalid widths and use after `movprfx`. Integration role is validator coverage for the top-half widening polynomial multiply. Study note: structure is identical to `pmullb-diagnostics.s`, confirming shared operand rules.
