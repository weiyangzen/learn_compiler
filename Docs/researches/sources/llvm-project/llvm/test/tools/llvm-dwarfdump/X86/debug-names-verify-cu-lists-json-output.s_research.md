# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-cu-lists-json-output.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-cu-lists-json-output.s`
- Purpose/role: JSON aggregation test for CU-list validation across multiple `.debug_names` contributions.
- Key points: it encodes one empty index, one index with a nonexistent CU offset, and one duplicate CU reference already covered elsewhere. Risk/study note: JSON mode intentionally suppresses the plain-text duplicate/non-covered detail lines checked with `CHECK-NOT`.
