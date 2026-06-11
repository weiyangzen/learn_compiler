# Research: sources/llvm-project/llvm/test/MC/Mips/set-nomacro.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-nomacro.s`
Comprehensive warning-policy test for `.set nomacro` in regular MIPS mode. It enumerates many pseudos (`li`, `la`, branch aliases, unaligned loads, PIC `jal`, etc.) and checks exactly which uses expand to multiple instructions; the study value is as a catalog of macro-expansion boundaries in the assembler.
