# Research: sources/llvm-project/llvm/test/Transforms/AtomicExpand/LoongArch/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/LoongArch/lit.local.cfg`
Purpose: LoongArch AtomicExpand local config with explicit IR suffix restriction. Important config: `config.suffixes = [".ll"]`, then checks membership in `set(config.root.targets_to_build.split())` rather than `config.root.targets`. Dependencies/integration: only `.ll` tests are considered, and the suite keys off the raw CMake-style `targets_to_build` string. Risks/study notes: slightly different target source than neighboring configs; useful to note when debugging inconsistent enablement.
