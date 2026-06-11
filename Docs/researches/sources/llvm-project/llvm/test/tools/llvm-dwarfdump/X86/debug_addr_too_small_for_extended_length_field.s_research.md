# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_too_small_for_extended_length_field.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_too_small_for_extended_length_field.s`
- Purpose/role: negative parsing test for a section too short to hold the full 8-byte extended length after the DWARF64 marker.
- Key points: the section has `0xffffffff` plus only seven trailing bytes. It isolates early extractor bounds checks for DWARF64 header reads.
