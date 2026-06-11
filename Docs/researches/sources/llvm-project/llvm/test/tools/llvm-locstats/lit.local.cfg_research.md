# Research: sources/llvm-project/llvm/test/tools/llvm-locstats/lit.local.cfg

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-locstats/lit.local.cfg`
Purpose: lit gate for `llvm-locstats` tests. It disables the subtree unless `config.llvm_locstats_used` is true. Integration role: keeps tests from running when the tool is unavailable in the build. Risk/study note: simple feature gating, no per-test nuance.
