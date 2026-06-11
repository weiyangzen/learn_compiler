# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-buckets.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-buckets.s`
- Purpose/role: negative verifier test for an out-of-range bucket value in the `.debug_names` hash table.
- Key points: bucket count is `2`, name count is `1`, but bucket 0 points to `2`; the rest of the contribution is otherwise coherent. Study this for bucket-range invariants separate from hash correctness.
