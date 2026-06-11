# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-unhashed-names.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-unhashed-names.s`
- Purpose/role: verifier test for names present in the name table but unreachable from any bucket range.
- Key points: only `bar` and `barfuz` are bucket-covered; `foo` and `baz` exist as strings/hash/offset triples but lie outside hash-table coverage. This checks completeness of the hash-table partition, not DIE linkage.
