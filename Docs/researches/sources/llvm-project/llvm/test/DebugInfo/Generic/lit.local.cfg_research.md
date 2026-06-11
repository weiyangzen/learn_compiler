# Research: sources/llvm-project/llvm/test/DebugInfo/Generic/lit.local.cfg

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Generic/lit.local.cfg`
Generic debug-info gate: disables tests when there is no target triple, and also excludes `nvptx` and `xcore`. The role is to keep “generic” tests on targets with sufficiently standard debug-info behavior.
