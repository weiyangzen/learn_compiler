# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecd-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecd-diagnostics.s`
Negative coverage for `uqdecd`, extending scalar checks with vector-form restrictions and MOVPRFX hazards. Important cases are invalid element width on `z0.s`, bad predicate patterns/immediates, and “unpredictable after predicated movprfx”; this ties parser validation to post-parse hazard diagnostics.
