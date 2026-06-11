# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-gnu.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-gnu.s`
Purpose: exercises GNU extension `.debug_macro` format (version 4) rather than DWARFv5 standard opcodes. Important opcodes are `DW_MACRO_GNU_start_file`, `define_indirect`, `undef_indirect`, and `transparent_include`, with strings in `.debug_str` and nested imported unit `.Lmacro1`. Dependency is dwarfdump’s legacy GNU macro decoder. Study note: it demonstrates that the tool must keep separate opcode vocabularies for GNU and standard formats.
