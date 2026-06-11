# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdech-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdech-diagnostics.s`
Diagnostics for `uqdech`, mirroring `uqdecd` but for halfword vector form `z?.h`. It validates element-width enforcement, predicate-pattern checks, immediate range `[1,16]`, and predicated-MOVPRFX unpredictability messages; risk is high duplication with width-specific only differences.
