# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loclists_multiple.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loclists_multiple.s`
- Purpose/role: positive test that multiple independent `.debug_loclists` contributions in one section are dumped sequentially.
- Key points: each contribution has its own DWARF5 header and one `DW_LLE_offset_pair` list. This checks contribution iteration rather than entry-kind breadth.
