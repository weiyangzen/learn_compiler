# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-cu-index.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-cu-index.s`
Purpose: positive parser/dumper test for standard DWARFv5 `.debug_cu_index`. It covers v5 header layout (`.short` version + padding) and modern column names including `LOCLISTS`, `MACRO`, and `RNGLISTS`. Dependency is the standards-compliant package-index parser. Risk: easy place to regress column-name mapping or version-specific header interpretation.
