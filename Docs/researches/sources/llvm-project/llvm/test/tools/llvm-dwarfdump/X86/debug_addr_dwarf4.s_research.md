# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_dwarf4.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_dwarf4.s`
- Purpose/role: legacy compatibility test showing `-debug-addr` can dump a DWARF4-style raw address pool without a DWARF5 table header.
- Key points: `.debug_info` is v4 and `.debug_addr` is just two longs. Study note: this covers non-standard-but-supported historical interpretation logic.
