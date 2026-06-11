# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_dwarf64.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_dwarf64.s`
- Purpose/role: positive dump test for a DWARF64-format `.debug_addr` header.
- Key points: it uses the `0xffffffff` marker, 64-bit unit length, DWARF5 version, and 32-bit addresses in the payload. Important for extended-length parsing, not large address values.
