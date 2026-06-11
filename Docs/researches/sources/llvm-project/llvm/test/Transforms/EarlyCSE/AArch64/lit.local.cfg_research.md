# Research: sources/llvm-project/llvm/test/Transforms/EarlyCSE/AArch64/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/EarlyCSE/AArch64/lit.local.cfg`
Purpose: AArch64 EarlyCSE local config. Config: narrows suffixes to `.ll`, derives `targets` from `targets_to_build`, and disables unless `"AArch64"` is present. Integration/risk: same alternate target-source pattern as some AtomicExpand configs.
