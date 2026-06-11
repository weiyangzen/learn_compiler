# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/slt.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/slt.s`
Purpose: covers signed/unsigned less-than compare instructions and immediate forms: `xvslt.*`, `xvslti.*`, `xvslt.*u`, and `xvslti.*u`. Role: protects compare opcode mapping and immediate parsing for another major comparator family. Study note: reading `seq.s`, `sle.s`, and `slt.s` together gives the comparator taxonomy.
