# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincw-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincw-diagnostics.s`
Negative diagnostics for `uqincw`, the word-width increment instruction, including element-width errors on `z0.d`, immediate range checks, invalid predicate patterns, and predicated-MOVPRFX hazards. It depends on shared SVE parser tables plus instruction-specific destination-width rules.
