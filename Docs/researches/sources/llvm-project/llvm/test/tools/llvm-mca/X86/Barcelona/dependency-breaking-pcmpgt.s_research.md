# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-pcmpgt.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-pcmpgt.s`
Self-`pcmpgt*` forms on XMM registers are treated as true zero idioms on Barcelona: 0 latency, 0.25 throughput, and no resource pressure, while MMX forms still execute normally. Its integration role is to verify rename-stage elimination for supported vector forms; risk: readers can easily overgeneralize this result to MMX or all compare idioms.
