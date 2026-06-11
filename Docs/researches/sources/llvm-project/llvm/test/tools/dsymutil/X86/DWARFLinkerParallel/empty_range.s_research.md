# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/empty_range.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/empty_range.s`
Handwritten x86_64 DWARF with a subprogram whose `DW_AT_ranges` points at an empty `.debug_ranges` entry. It verifies parallel dsymutil does not crash and drops the CU entirely; the critical configuration is the intentionally malformed range list.
