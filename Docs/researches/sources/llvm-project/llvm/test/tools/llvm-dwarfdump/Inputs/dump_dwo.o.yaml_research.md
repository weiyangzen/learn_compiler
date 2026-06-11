# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/dump_dwo.o.yaml

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/dump_dwo.o.yaml`
Synthetic ELF relocatable object used as `llvm-dwarfdump` input for split-DWARF/DWO handling. It contains a small `.text` with `_Z3foov` and `main`, plus skeleton DWARF v5 sections (`.debug_info`, `.debug_abbrev`, `.debug_str_offsets`, `.debug_line`) and split-DWARF-related data in `DWARF.debug_str` and `DWARF.debug_addr`. Important integration points are the relocations from `.debug_info` into `.debug_abbrev`, `.debug_line`, `.debug_str_offsets`, and `.debug_addr`, plus GNU pubnames/pubtypes and `.llvm_addrsig`; these exercise address/string/index resolution in the dumper. Main risk is brittleness: offsets, relocation addends, and section ordering are hand-authored and tightly coupled to expected decoder behavior.
