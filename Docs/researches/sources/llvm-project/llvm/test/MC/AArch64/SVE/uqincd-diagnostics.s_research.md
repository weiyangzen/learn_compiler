# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincd-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincd-diagnostics.s`
Diagnostics for `uqincd` covering scalar/vector result constraints, bad predicate patterns, immediate range enforcement, and predicated-MOVPRFX unpredictability. The visible logic couples element-width checking (`z0.s` rejected) with the generic SVE post-parse movprfx validator.
