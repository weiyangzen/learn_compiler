# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_defaulted.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_defaulted.s`
Assembly test demonstrating printing of `DW_AT_defaulted` enumerators. The abbrev table defines a `DW_TAG_subprogram` child carrying `DW_AT_defaulted` as `DW_FORM_data1`, and `.debug_info` instantiates values `0`, `1`, and `2`, checked as `DW_DEFAULTED_no`, `_in_class`, and `_out_of_class`. It depends on `llvm-mc` object emission and verbose dwarfdump attribute decoding. Risk is low; the test is narrowly scoped to enum-name pretty-printing.
