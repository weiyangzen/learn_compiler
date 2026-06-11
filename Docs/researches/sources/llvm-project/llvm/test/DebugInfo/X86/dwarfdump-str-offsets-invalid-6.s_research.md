# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-invalid-6.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-invalid-6.s`
Purpose: negative test for overlapping DWARFv5 string-offset contributions. Two v5 CUs reference overlapping bases in `.debug_str_offsets`; expected result is an overlap error. Dependencies are CU header parsing, `DW_AT_str_offsets_base` collection, and overlap detection across contributions. Risk: overlap bugs can cause one CU to borrow another’s string table without obvious symptoms.
