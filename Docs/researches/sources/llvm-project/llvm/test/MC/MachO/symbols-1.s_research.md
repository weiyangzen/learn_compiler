# Research: sources/llvm-project/llvm/test/MC/MachO/symbols-1.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/symbols-1.s`
Purpose: baseline symbol-table ordering and classification test for locals, global definitions, and global undefineds on both i386 and x86_64 Mach-O. Symbols `sym_local_*`, `sym_globl_def_*`, and `sym_globl_undef_*` all share address 0, so the test is mainly about symbol kind/order and Dysymtab partitioning. Integration role: fundamental sanity coverage for Mach-O symbol emission across 32-bit and 64-bit x86.
