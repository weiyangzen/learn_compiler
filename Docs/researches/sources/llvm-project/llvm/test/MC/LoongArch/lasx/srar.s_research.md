# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/srar.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/srar.s`
Purpose: covers rounding arithmetic-right-shift register and immediate forms `xvsrar.*` / `xvsrari.*`. Role: regression for rounded signed shift opcodes. Study note: the distinction from plain `sra` is only mnemonic/encoding at MC level, so these dedicated tests are necessary.
