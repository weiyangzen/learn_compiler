# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-v5.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-v5.s`
Purpose: baseline DWARFv5 `.debug_macro` test in DWARF32 format with nested files, `define_strp`, `undef_strp`, and imported secondary macro unit. Important symbols are `.Lcu_macro_begin0` and `.Lmacro1`; strings live in `.debug_str`. Dependency is standard v5 macro decoding and import-offset handling. Risk: output is formatter-sensitive, but it provides core functional coverage.
