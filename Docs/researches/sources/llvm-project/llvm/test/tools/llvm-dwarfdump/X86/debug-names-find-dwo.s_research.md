# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-find-dwo.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-find-dwo.s`
- Purpose/role: tests `-find=foobar` through a split DWARF skeleton unit plus `.dwo` payload, proving lookup can resolve name-index entries into dwo DIEs.
- Key points: skeleton CU carries GNU dwo linkage fields and `.debug_names`; real `DW_TAG_variable` lives in `.debug_info.dwo` with `.debug_abbrev.dwo`, `.debug_str_offsets.dwo`, and `.debug_addr`. Study this for cross-section integration between name index, dwo ID, and split-DWARF content.
