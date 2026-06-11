# Research: sources/llvm-project/llvm/test/MC/AArch64/directive-arch.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/directive-arch.s`
Purpose: positive `.arch` directive coverage across architecture levels and extensions. Important symbols are `armv8-a+crypto`, `armv8.1-a`, `armv9-a+cmpbr/fprcvt/f8f16mm/f8f32mm`, and representative instructions; integration is feature-set replacement by `.arch`, with risk that later directives fail to fully reset prior state.
