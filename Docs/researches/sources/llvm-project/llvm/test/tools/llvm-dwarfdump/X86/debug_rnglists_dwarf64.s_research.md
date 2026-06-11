# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_rnglists_dwarf64.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_rnglists_dwarf64.s`
- Purpose/role: positive test for a DWARF64 `.debug_rnglists` contribution with 64-bit offset entries.
- Key points: the table uses extended length, offset-entry count `2`, and two one-byte end-of-list lists pointed to by 64-bit offsets. It isolates DWARF64 table/header mechanics from complex range encodings.
