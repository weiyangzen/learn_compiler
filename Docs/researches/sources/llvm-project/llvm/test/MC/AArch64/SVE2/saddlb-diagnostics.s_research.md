# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlb-diagnostics.s`
Purpose: negative tests for `saddlb`, rejecting same-width inputs and use after `movprfx`. Integration role is validator coverage for signed add-long bottom-half. Study note: the file is intentionally minimal because the width ladder is the core rule.
