# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_strp.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_strp.yaml`
Purpose: checks a `DW_FORM_strp` offset beyond `.debug_str` bounds is diagnosed. The DWARF is a single CU DIE with `DW_AT_name = 0x1234` and a one-byte string section containing only `""`; integration is string-form validation during DIE verification, and the case is intentionally minimal to isolate `strp` bounds logic.
