# Research: sources/llvm-project/llvm/test/MC/MachO/eh_symbol.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/eh_symbol.s`
Purpose: confirms `llvm-mc` does not invent `foo.eh` symbols when emitting `.debug_frame`. The only expected symbol is `_f`. Study note: this is symbol-table hygiene around DWARF frame generation.
