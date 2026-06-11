# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_language_name.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_language_name.s`
Assembly test for `DW_AT_language_name` decoding. It intentionally emits the attribute twice in one CU, with one known value (`3` => `DW_LNAME_C`) and one zero/unknown value, and checks verbose output. Integration is with attribute-form decoding in `.debug_abbrev` and symbolic rendering in `.debug_info`. Study note: duplicated attribute use is artificial and exists only to probe decoding paths, not DWARF realism.
