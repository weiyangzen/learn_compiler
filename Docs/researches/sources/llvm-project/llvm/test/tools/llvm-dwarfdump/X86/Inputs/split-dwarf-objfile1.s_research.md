# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/split-dwarf-objfile1.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/split-dwarf-objfile1.s`
Hand-written ELF assembly for one split-DWARF DWO object. Native code defines `_Z2f1v` calling local `_ZL1xv`; `.debug_info.dwo` and `.debug_abbrev.dwo` model an abstract inline subprogram, variable `var`, base type `int`, concrete subprogram DIEs, `DW_TAG_inlined_subroutine`, and `DW_TAG_GNU_call_site`, with strings in `.debug_str.dwo` and indices in `.debug_str_offsets.dwo`. Integration role is to provide one DWO half that can later be combined or cross-checked against skeleton units. Risk is high due to GNU split-DWARF forms (`DW_FORM_GNU_str_index`, `DW_FORM_GNU_addr_index`) and many internal references.
