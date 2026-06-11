# Research: sources/llvm-project/llvm/test/MC/MachO/string-table.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/string-table.s`
Purpose: verifies undefined symbol names and relocations are recorded correctly in the Mach-O string table. `movl $a, b` produces two relocations and two undefined extern symbols `a` and `b`. Integration role: symbol-name storage and relocation symbol-index correctness.
