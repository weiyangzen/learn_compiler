# Research: sources/llvm-project/llvm/test/DebugInfo/XCOFF/lit.local.cfg

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/XCOFF/lit.local.cfg`
Purpose: target gate for XCOFF debug-info tests. It marks the directory unsupported unless `"PowerPC"` is present in `config.root.targets`, so the suite only runs where the backend exists.
