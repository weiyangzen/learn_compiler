# Research: sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-reloc.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-reloc.s`
Purpose: broad x86_64 relocation suite covering branches, GOT/GOTPCREL, RIP-relative loads/stores, subtractor pairs, DWARF relocations, overlapping local/non-local labels, literal-section references, and GOT use in `cmpq`. Important symbols include `_foo`, `_bar`, `_prev`, `_f2`, `_f3`, `L4`, `L5`, `f6`, `L6`, and `_ext_foo`. Study note: this is one of the central reference files for Mach-O x86_64 relocation lowering behavior.
