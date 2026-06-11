# Research: sources/llvm-project/llvm/test/tools/dsymutil/AArch64/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/AArch64/lit.local.cfg`
Purpose: local dsymutil config for AArch64 tests. Important config: requires `"AArch64"` target support, sets `LSAN_OPTIONS` suppressions when sanitizers are enabled, and limits suffixes to `.test`, `.cpp`, `.c`. Dependencies/integration: relies on `os` from the surrounding lit context and a local `suppressions.txt`. Risks/study notes: sanitizer-specific environment mutation can affect debugging of unrelated failures in this subtree.
