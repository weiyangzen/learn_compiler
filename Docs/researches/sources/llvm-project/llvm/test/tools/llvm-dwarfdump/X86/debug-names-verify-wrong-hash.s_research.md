# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-wrong-hash.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-wrong-hash.s`
- Purpose/role: verifier test for incorrect name hashes and bucket/hash mismatch.
- Key points: `baz` is intentionally given the wrong hash, and bucket 1 points at that mismatched hash even though it belongs to bucket 0. Good reference for verifying the hash algorithm contract and bucket assignment.
