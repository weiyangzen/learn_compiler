# Research: sources/llvm-project/llvm/test/tools/gold/lit.local.cfg

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/gold/lit.local.cfg`
Top-level gold test gate: requires `ld_plugin` and disables the suite under ASan/MSan/UBSan because gold cannot load instrumented plugins. This is defensive harness configuration.
