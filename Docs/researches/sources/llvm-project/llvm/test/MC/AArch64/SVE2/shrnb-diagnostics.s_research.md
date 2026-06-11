# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/shrnb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shrnb-diagnostics.s`
Purpose: negative tests for `shrnb`, covering width-dependent immediate ranges, invalid same-width forms, and MOVPRFX hazards. Integration role is validator coverage for shift-right narrow bottom without rounding. Study note: immediate ranges are the same as `rshrnb` but without the rounding semantics.
