# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-loclists.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-loclists.s`
Purpose: ensures v5 package CUs pull location lists from `.debug_loclists.dwo`, including both `DW_FORM_sec_offset` and `DW_FORM_loclistx` attributes. The real loclists table is deliberately preceded by a dummy table so the index’s base offset must be honored; entries `LLL0` and `LLL1` use `DW_LLE_startx_length`. Dependencies are v5 DWP index routing and loclists table-offset arithmetic. Study note: this is the v5 replacement for the older `dwp-v2-loc.s`.
