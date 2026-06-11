# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/debug_line_reserved_length.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/debug_line_reserved_length.s`
Focused malformed `.debug_line` fixture containing a valid unit, a bogus reserved unit length `0xfffffffe`, and another valid unit. It tests that dwarfdump diagnoses the reserved-length case without losing synchronization and can continue to later data. Dependencies are minimal beyond line-section iteration. Study note: this is a recovery test, not a semantic line-program test.
