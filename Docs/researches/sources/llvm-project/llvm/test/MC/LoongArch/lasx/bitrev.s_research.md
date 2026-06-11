# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitrev.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitrev.s`
Purpose: encode/decode regression for `xvbitrev.*` and immediate `xvbitrevi.*`. Important detail: each width has its own legal immediate range and opcode slot. Role: protects both register-register and register-immediate bit-reversal mnemonics. Study note: the file is a compact example of how LASX suffixes imply different immediate widths.
