# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/addp.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addp.s`
Positive MC test for predicated `addp` across `.b/.h/.s/.d`, including MOVPRFX compatibility. The important visible symbols are the tied first source/destination register and restricted predicate usage; study how the printer preserves that exact form.
