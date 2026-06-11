# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/verify_split_dwarf_debug_names_ftus_dwo.yaml

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/verify_split_dwarf_debug_names_ftus_dwo.yaml`
DWO-side relocatable object carrying `.debug_info.dwo`, `.debug_str_offsets.dwo`, `.debug_str.dwo`, `.debug_abbrev.dwo`, and `.debug_line.dwo` for a “full type units” split-DWARF case. Visible strings include `IntegerType`, `CustomType`, `CarpType`, `main`, `int`, and `main.cpp`, indicating this input stresses type/name materialization from DWO data alone. It integrates with the companion executable skeleton that owns the `.debug_names` table. Risk is high coupling between abbreviated DIE encodings, string indices, and the executable’s accelerator-table expectations.
