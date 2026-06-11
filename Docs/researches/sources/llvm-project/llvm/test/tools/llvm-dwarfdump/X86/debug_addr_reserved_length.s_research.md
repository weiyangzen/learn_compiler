# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_reserved_length.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_reserved_length.s`
- Purpose/role: negative test for a reserved initial length value in `.debug_addr`.
- Key points: the first word is `0xfffffff0`, which should be rejected as an unsupported reserved unit length. This covers the gap between normal DWARF32 length and the DWARF64 escape value.
