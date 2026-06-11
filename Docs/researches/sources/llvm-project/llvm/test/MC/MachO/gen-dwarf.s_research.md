# Research: sources/llvm-project/llvm/test/MC/MachO/gen-dwarf.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/gen-dwarf.s`
Purpose: end-to-end DWARF generation test for Mach-O i386, covering `.debug_abbrev`, `.debug_info`, `.debug_aranges`, and `.debug_line`. Important visible symbols are `_bar`, `_foo`, `_baz`, and `_x`, with label DIEs emitted for the code labels. Study note: this is the canonical baseline for assembler-generated DWARF on Darwin.
