# Research: sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-diff-relocs.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-diff-relocs.s`
Purpose: comprehensive x86_64 Mach-O relocation matrix for branches, RIP-relative data accesses, absolute data pointers, and section/symbol differences across `__text` and `__data`. Important symbols `_foo`, `_g0.._g3`, local labels `L0..L3`, and many commented FIXMEs document intentional divergences from Darwin `as`. Study note: this file is a major reference for current LLVM behavior and known compatibility gaps.
