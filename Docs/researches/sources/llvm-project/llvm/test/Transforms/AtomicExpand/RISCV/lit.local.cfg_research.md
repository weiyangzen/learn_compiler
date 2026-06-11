# Research: sources/llvm-project/llvm/test/Transforms/AtomicExpand/RISCV/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/RISCV/lit.local.cfg`
Purpose: RISCV AtomicExpand local config with `.ll` suffix narrowing. Config: sets `config.suffixes = [".ll"]`, derives `targets` from `config.root.targets_to_build.split()`, and disables unless `"RISCV"` is present. Dependencies/integration: same mixed use of `targets_to_build` seen in some newer suites. Risks/study notes: target-source inconsistency vs `config.root.targets` may matter if one is normalized differently.
