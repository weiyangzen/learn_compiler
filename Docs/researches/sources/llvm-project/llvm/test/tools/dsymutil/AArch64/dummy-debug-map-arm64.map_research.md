# Research: sources/llvm-project/llvm/test/tools/dsymutil/AArch64/dummy-debug-map-arm64.map

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/AArch64/dummy-debug-map-arm64.map`
Purpose: synthetic debug-map YAML for dsymutil AArch64 tests. Important schema: top-level `triple: 'arm64-apple-darwin'`, object list with filenames `1.o`/`2.o`/`3.o`, and symbol records carrying `sym`, `objAddr`, `binAddr`, and `size`. Dependencies/integration: used where exact object contents are secondary and dsymutil only needs a plausible debug map. Risks/study notes: comments explicitly note dsymutil tolerates missing objects/symbols, so this is intentionally partial.
