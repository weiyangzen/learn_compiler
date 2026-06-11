# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/verify_split_dwarf_debug_names_main_dwo.yaml

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/verify_split_dwarf_debug_names_main_dwo.yaml`
Minimal DWO companion for the `main` split-DWARF debug-names test. It contributes DWO string tables, offsets, abbrevs, and one `.debug_info.dwo` CU with names like `main`, `Foo`, `f`, `x`, `int`, `main.cpp`, and `main.dwo`. This file exists to let the executable-side `.debug_names` index resolve into actual DWO DIE content. Study note: the visible payload is enough to infer it targets DWO-only name/type material, but not full semantic source structure.
