# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-no-buckets.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-no-buckets.s`
- Purpose/role: positive verification test that a name index without a hash table is accepted but warned about.
- Key points: bucket count is zero while names and entries are still present linearly. Integration role: confirms verifier treats missing hash tables as degraded but not invalid.
