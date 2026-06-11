# Research: sources/llvm-project/llvm/test/MC/AArch64/lit.local.cfg

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/lit.local.cfg`
Purpose: local lit configuration gate for the directory. It marks tests unsupported when `"AArch64"` is absent from `config.root.targets`; integration is test harness configuration, with no codegen risk beyond accidentally running unsupported tests.
