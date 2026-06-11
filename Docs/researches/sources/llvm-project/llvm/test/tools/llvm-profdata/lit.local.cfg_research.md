# Research: sources/llvm-project/llvm/test/tools/llvm-profdata/lit.local.cfg

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-profdata/lit.local.cfg`
Extends lit suffix handling to include `.proftext`. Integration is straightforward: it lets local `llvm-profdata` tests treat textual profile fixtures as test files. Risk is negligible.
