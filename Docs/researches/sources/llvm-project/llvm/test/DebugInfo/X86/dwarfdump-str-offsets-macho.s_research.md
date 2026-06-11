# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-macho.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-macho.s`
Purpose: Mach-O-specific v5 string-offsets test, paralleling the ELF coverage but using `__DWARF,__debug_*` section names and mixed `DW_FORM_strx`, `strx1/2/3/4`. It has one DWARF32 CU, one DWARF64 CU, and one type unit sharing a handcrafted `__debug_str_offs` section with a gap and mixed-width contributions. Dependencies are Mach-O section mapping and string-index resolution across multiple form widths. Risk: object-format differences here are easy to overlook if only ELF tests exist.
