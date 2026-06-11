# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-strp-dwo.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-strp-dwo.s`
Purpose: positive DWO-path test for `.debug_macro.dwo` using `DW_MACRO_*_strp`. Strings are stored in `.debug_str.dwo`, and macro operands are section-relative offsets (`label - .debug_str.dwo`). Dependency is split-DWARF section naming and `.dwo` string resolution. Risk: `.dwo` sections often have slightly different relocation/basing rules from normal sections.
