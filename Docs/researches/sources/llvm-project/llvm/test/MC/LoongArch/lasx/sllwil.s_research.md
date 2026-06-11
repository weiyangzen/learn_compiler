# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/sllwil.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/sllwil.s`
Purpose: verifies widening left-shift instructions `xvsllwil.*` and unsigned-source forms. Role: protects another width/suffix-dense family combining widening and shift-by-immediate semantics. Study note: immediate maxima scale with source lane width, which is why these mnemonics are also covered in `invalid-imm.s`.
