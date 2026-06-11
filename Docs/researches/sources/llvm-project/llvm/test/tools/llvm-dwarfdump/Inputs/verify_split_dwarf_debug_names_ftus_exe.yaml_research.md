# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/verify_split_dwarf_debug_names_ftus_exe.yaml

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/verify_split_dwarf_debug_names_ftus_exe.yaml`
Executable skeleton for the FTU split-DWARF debug-names test. It provides code/data sections, a DWARF v5 skeleton CU, `.debug_names`, line info, and `debug_str` entries naming `CarpType`, `CustomType`, `IntegerType`, `main`, and `main.dwo`. Integration role is to verify that the executable’s accelerator table can reference multiple DWO-provided entities and that `debug_addr`/`debug_str_offsets` coordination works. The `.debug_names` hex blob and string-index ordering are the fragile points.
