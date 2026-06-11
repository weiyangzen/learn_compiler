# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/stats-v5-ranges-dwo.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/stats-v5-ranges-dwo.s`
Purpose: checks `llvm-dwarfdump --statistics` counts bytes within functions correctly for DWARF v5 split DWARF using `rnglists`/`addr` tables. Key pieces are the skeleton unit in `.debug_info`, split unit in `.debug_info.dwo`, matching `.debug_rnglists` and `.debug_rnglists.dwo`, `.debug_addr`, and function fragments `_Z2f3v.__part.{1,2}`; integration spans skeleton/DWO resolution and v5 `DW_FORM_rnglistx`, and the main risk is incorrect joining of indexed addresses/range lists across split units.
