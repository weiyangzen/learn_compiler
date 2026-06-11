# Research: sources/llvm-project/llvm/test/Transforms/AggressiveInstCombine/ARM/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/AggressiveInstCombine/ARM/lit.local.cfg`
Purpose: ARM-only filter for AggressiveInstCombine tests. Config: disables tests when `"ARM"` is absent from `config.root.targets`. Integration/risk: standard per-target lit gating.
