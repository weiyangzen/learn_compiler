# Research: sources/llvm-project/llvm/test/MC/AVR/inst-rcall.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-rcall.s`
Relative call fixup test using PC-relative expressions like `.+0`, `.-8`, and inserted `.short 0xdfea` filler. Key dependency is relocation `R_AVR_13_PCREL`; study note is that object disassembly prints placeholder `rcall .-2` plus relocation, so source intent is verified through reloc records.
