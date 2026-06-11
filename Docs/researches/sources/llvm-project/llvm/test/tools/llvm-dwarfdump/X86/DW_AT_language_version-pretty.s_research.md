# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_language_version-pretty.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_language_version-pretty.s`
Test for human-readable rendering of `DW_AT_language_version` when paired with `DW_AT_language_name`. It validates both verbose and non-verbose modes: verbose shows raw numeric plus friendly label (`201112 C11`), non-verbose collapses to `C11`/`Unknown`. The important symbols are the abbrev entries for `DW_AT_language_name` and `DW_AT_language_version` and the two CU instances using known and unknown values. Risk is formatter churn: output-style changes can break both check modes.
