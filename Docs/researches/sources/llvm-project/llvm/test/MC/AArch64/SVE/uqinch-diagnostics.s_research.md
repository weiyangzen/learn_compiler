# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqinch-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqinch-diagnostics.s`
Negative coverage for `uqinch`, validating halfword vector destinations, scalar-only operand count for non-vector forms, bad immediates, pattern validation, and predicated-MOVPRFX rejection. Risks are duplicated logic and brittle error-text matching, but that is exactly what the file guards.
