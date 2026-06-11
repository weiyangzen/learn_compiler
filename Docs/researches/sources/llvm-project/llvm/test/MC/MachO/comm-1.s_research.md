# Research: sources/llvm-project/llvm/test/MC/MachO/comm-1.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/comm-1.s`
Purpose: validates `.comm` symbol emission on i386 Mach-O, including size, alignment, and `NoDeadStrip`. Symbols `sym_comm_A/B/C/D` remain undefined externals with their size encoded in `Value`, and `sym_comm_D` carries alignment flags. Study note: Mach-O common symbols live in the symbol table rather than a concrete section at assembly time.
