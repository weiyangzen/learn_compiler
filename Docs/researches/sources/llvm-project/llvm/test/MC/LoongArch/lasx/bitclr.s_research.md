# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitclr.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitclr.s`
Purpose: tests register and immediate LASX bit-clear instructions `xvbitclr.*` and `xvbitclri.*`. Important symbols are width-specific immediate forms whose legal ranges differ by lane size. Role: protects opcode selection plus immediate-field packing for this family. Study note: `invalid-imm.s` is the complementary diagnostic map for the same mnemonics.
