# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rnglists.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rnglists.s`
Purpose: baseline DWARF32 v5 rnglists test with full CUs, split CU, valid `DW_FORM_sec_offset` and `DW_FORM_rnglistx`, and invalid base/offset cases. The `.debug_rnglists` and `.debug_rnglists.dwo` tables model both direct range lists and offset-table-indexed lookup. Dependencies are v5 unit parsing, range-list decoding, and split/package semantics. Risk/study note: this is the central 32-bit coverage file for rnglists behavior.
