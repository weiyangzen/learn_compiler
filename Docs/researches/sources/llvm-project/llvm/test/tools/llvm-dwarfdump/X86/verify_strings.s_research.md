# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_strings.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_strings.s`
Purpose: exercises verifier diagnostics for `DW_FORM_strx`, `DW_FORM_line_strp`, and `.debug_str_offsets` interactions. It builds four separate v5 CUs to cover invalid `str_offsets_base`, oversized string index, bad string-offset-table entry beyond `.debug_str`, and bad line-string offset beyond `.debug_line_str`; integration is string-resolution logic across multiple sections, and the risk is that failures must be attributed to the right layer (missing table vs bad index vs bad target offset).
