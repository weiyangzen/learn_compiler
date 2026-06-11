# Research: sources/llvm-project/llvm/test/Object/ARM/lit.local.cfg

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/ARM/lit.local.cfg`
Purpose: lit gate for ARM-specific object tests. It only checks for `"ARM"` in `config.root.targets` and marks the directory unsupported otherwise. Study note: this is infrastructure, not format logic.
