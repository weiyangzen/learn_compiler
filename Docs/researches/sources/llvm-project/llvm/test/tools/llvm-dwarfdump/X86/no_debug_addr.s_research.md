# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/no_debug_addr.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/no_debug_addr.s`
Purpose: checks verbose dumping of a `.debug_rnglists.dwo` table that uses address indexes even though no `.debug_addr` section is present. Important symbols are `DW_FORM_rnglistx`, `DW_RLE_base_addressx`, `DW_RLE_offset_pair`, and `DW_RLE_startx_length` in a DWO compile unit. Dependencies are ELF split-DWARF-style sections and `llvm-dwarfdump -v`; integration role is graceful fallback printing for address-indexed range lists. Risk: depends on exact multiline formatting of verbose rnglists.
