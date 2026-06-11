# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1d-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1d-diagnostics.s`
Extensive negative test for `st1d`; it checks `mul vl` immediate bounds, restricted predicate rules, vector-list syntax, required scalar register shift `lsl #3`, scalar+vector addressing restrictions including explicit shift requirements, vector-base addressing width and index-multiple constraints, and `movprfx` hazards. Study note: compared with `st1b`, the dominant extra rule is element-size-scaled addressing (`#3` shift, multiples of 8, range `[0,248]`).
