# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rela-dwo.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rela-dwo.s`
Purpose: warns when true DWARF `.dwo` sections unexpectedly carry relocations, while ignoring non-debug sections whose names merely end in `.dwo`. The main split CU uses `.debug_abbrev.dwo`, `.debug_info.dwo`, `.debug_str_offsets.dwo`, and `.debug_str.dwo`; explicit `.reloc` directives inject relocations to trigger warnings. Dependencies are split-DWARF consumers and relocation scanning. Study note: this is a policy/diagnostic test, not a decoding test.
