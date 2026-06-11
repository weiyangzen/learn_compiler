# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_language_version.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_language_version.s`
Companion test that emits `DW_AT_language_version` without `DW_AT_language_name`. It ensures dwarfdump falls back to numeric rendering in both verbose and non-verbose modes instead of inventing a language-specific label. Important details are two forms of the same attribute (`data4` and `data2`) exercised in one CU. Integration role is negative-path coverage for the pretty-printer.
