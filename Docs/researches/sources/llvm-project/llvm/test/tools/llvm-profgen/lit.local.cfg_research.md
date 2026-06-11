# Research: sources/llvm-project/llvm/test/tools/llvm-profgen/lit.local.cfg

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-profgen/lit.local.cfg`
Local lit config for `llvm-profgen`. It restricts suffixes to `.test`, `.ll`, `.s`, `.yaml` and marks the suite unsupported unless `"X86"` is present in `config.root.targets`. Integration is architecture gating for tests that assume x86 support.
