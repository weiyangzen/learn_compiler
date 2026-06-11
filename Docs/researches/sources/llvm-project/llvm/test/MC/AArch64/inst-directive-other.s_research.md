# Research: sources/llvm-project/llvm/test/MC/AArch64/inst-directive-other.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/inst-directive-other.s`
Purpose: compares `.inst` with `.long` across Mach-O, COFF, ELF, and big-endian ELF. Key point is `.inst` always denotes instruction bytes while `.long` is target-endian data, affecting disassembly and data/code mapping; integration is section byte emission plus mapping-symbol semantics.
