# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-entries.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-entries.s`
- Purpose/role: targeted negative test for name-table entry validation: bad strings, invalid CU index, out-of-range DIE offsets, tag/name mismatches, missing terminators, and empty entry lists.
- Key points: the setup intentionally creates many distinct failure modes inside one contribution, including anonymous namespace name normalization and linkage-name mismatch behavior. This is a dense map of per-entry verifier checks.
