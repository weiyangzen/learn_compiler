# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc-word.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-word.s`
Data directive size test showing `.word 0` produces a 2-byte object on PPC in this assembler dialect. The key study note is that PPC MC here treats `.word` as 16-bit, unlike many other assemblers where it is 32-bit, so this file documents a target-specific directive semantic.
