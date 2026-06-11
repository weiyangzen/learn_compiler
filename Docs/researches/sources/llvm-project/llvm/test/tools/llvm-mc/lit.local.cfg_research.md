# Research: sources/llvm-project/llvm/test/tools/llvm-mc/lit.local.cfg

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mc/lit.local.cfg`
Purpose: lit gate for `llvm-mc` tests that require a usable default triple for object emission. Important logic is checking `"object-emission"` in `config.available_features`. Integration role: filters out tests that would otherwise fail for environment reasons rather than code regressions. Risk/study note: this feature flag is broader than a target check and specifically ties the subtree to assembler/object-output capability.
