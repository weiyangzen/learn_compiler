# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/clz.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/clz.s`
Purpose: same pattern for `xvclz.{b,h,w,d}` count-leading-zeros. Important symbols are width-specific encodings for a unary integer op. Role: ensures the assembler and disassembler agree on these opcodes. Study note: reading `clo.s` and `clz.s` together shows adjacent unary vector bitcount-style instruction slots.
