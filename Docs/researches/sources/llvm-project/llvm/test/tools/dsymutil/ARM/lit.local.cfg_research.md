# Research: sources/llvm-project/llvm/test/tools/dsymutil/ARM/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/ARM/lit.local.cfg`
Purpose: local dsymutil config for ARM tests. Important config: requires `"ARM"` support, injects `LSAN_OPTIONS` suppressions under sanitizers, and sets suffixes to `.test`, `.cpp`, `.c`. Integration/risk: same pattern as the AArch64 subtree.
