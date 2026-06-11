# Research: sources/llvm-project/llvm/test/MC/X86/PREFETCH-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/PREFETCH-64.s`
- Purpose: x86-64 encoding test for data and instruction prefetch mnemonics.
- Important coverage: `prefetch*`, `prefetchw`, `prefetchwt1`, and newer `prefetchit0/prefetchit1`; memory forms cover absolute disp32 and RIP-like x86-64 addressing via base/index forms, though not `%rip` here.
- Integration role and study notes: validates opcode-group selector mapping in 64-bit mode and extends coverage to instruction-cache prefetch opcodes. Compared with the 32-bit file, this one is cleaner and more complete.
