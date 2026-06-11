# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/rotr.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/rotr.s`
Purpose: checks rotate-right register and immediate forms `xvrotr.*` and `xvrotri.*`. Role: protects width-sensitive shift/rotate immediate parsing and opcode mapping. Study note: like other shift families, legal immediate ranges are validated centrally in `invalid-imm.s`.
