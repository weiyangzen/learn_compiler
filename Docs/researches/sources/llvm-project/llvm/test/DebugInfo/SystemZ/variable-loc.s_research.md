# Research: sources/llvm-project/llvm/test/DebugInfo/SystemZ/variable-loc.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/SystemZ/variable-loc.s`
- Purpose: large hand-authored DWARF/SystemZ object checking relocation forms and variable location encoding.
- Important symbols/config: comments call out expected `R_390_32` use for `DW_FORM_strp` and `R_390_64` for `DW_FORM_addr`; full `.debug_info`, `.debug_abbrev`, `.debug_str`, `.debug_line`, and function `main` are emitted manually; local vars `main_arr` and `val` use block-form `DW_AT_location`.
- Dependencies/integration: exercises assembler, relocations, DWARF section layout, and `llvm-dwarfdump -v`.
- Risks/study notes: extremely brittle by design; any DWARF encoding or relocation policy change can break it. It is valuable as a reference specimen for old DWARF v2-style hand encoding.
