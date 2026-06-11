# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loc_dwo.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loc_dwo.s`
- Purpose/role: ensures `.debug_loc.dwo` can be dumped standalone without requiring `.debug_info.dwo`.
- Key points: it encodes the pre-v5 split-DWARF flavor of `DW_LLE_startx_length` plus `DW_LLE_end_of_list`. This matters because `.debug_loc.dwo` uses a reduced entry-kind set compared with full DWARF5 loclists.
