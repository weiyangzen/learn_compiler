# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/split-dwarf.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/split-dwarf.s`
Skeleton split-DWARF input containing one code section but two separate skeleton CUs in `.debug_info`, each naming a different DWO file (`test1.dwo`, `test2.dwo`) while sharing the same line table and code range. Important attributes are `DW_AT_GNU_pubnames`, `DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, and `DW_AT_GNU_addr_base` declared in the abbrev. Its role is to test how dwarfdump handles multiple skeleton units pointing at different DWO companions from one object. Risk is conceptual as well as structural: the reused code range is synthetic and only valid for testing cross-linkage behavior.
