# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v2-loc.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v2-loc.s`
Purpose: ensures pre-v5 package CUs read location data from `.debug_loc.dwo`, with the base offset from `.debug_cu_index` applied. The split CU contains a variable `a` with `DW_AT_location` sec-offset zero; the index’s `DW_SECT_LOC` entry points into `.debug_loc.dwo` after 0x13 bytes of padding, so correct adjustment is observable. Dependencies are v2 package index interpretation and legacy DWO location-list decoding. Risk: off-by-base errors here produce valid-looking but wrong loclists.
