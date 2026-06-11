# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1b-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1b-diagnostics.s`
Extensive negative load/store test for `st1b`; it validates `mul vl` immediate range `[-8,7]`, restricted predicate usage, vector-list syntax, scalar+scalar and scalar+vector addressing constraints, vector+immediate index range `[0,31]`, and `movprfx` hazards for vector-addressed forms. This is one of the richest parser-spec files in the set and effectively documents all visible addressing modes for byte stores.
