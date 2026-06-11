# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/gnu_call_site.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/gnu_call_site.s`
Purpose: tests dumping of GNU call-site extension DIEs. Important symbols are `DW_TAG_GNU_call_site`, `DW_TAG_GNU_call_site_parameter`, `DW_AT_GNU_all_call_sites`, `DW_AT_abstract_origin`, and the exprlocs for location/value (`DW_OP_reg0`, `DW_OP_addr X`). Dependencies are hand-written `.debug_info`, `.debug_abbrev`, `.debug_str`, and `llvm-dwarfdump`; integration role is support for GNU DWARF extensions rather than standard DWARF tags alone. Risk: hardcoded offsets and GNU-only tags make it sensitive to pretty-printer naming.
