# Research: sources/llvm-project/llvm/test/MC/LoongArch/lit.local.cfg

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lit.local.cfg`
Purpose: local Lit configuration gate that marks the directory unsupported unless `LoongArch` is in `config.root.targets`. Dependency is the test harness config object, not MC code. Role: prevents false failures on builds without LoongArch backend support. Study note: this is the only non-assembly source in the subset and it scopes the entire directory.
