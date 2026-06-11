# Research: sources/llvm-project/llvm/test/Object/BPF/lit.local.cfg

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/BPF/lit.local.cfg`
Purpose: lit gate for BPF object tests. It depends on the `"BPF"` target being present in `config.root.targets`. Study note: any missing BPF backend causes these tests to be skipped rather than fail.
