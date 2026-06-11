# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/wrffr-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/wrffr-diagnostics.s`
Negative diagnostics for `wrffr`, specifically proving only `p?.b` is legal. This depends on predicate register element-suffix validation and exact `invalid predicate register` wording.
