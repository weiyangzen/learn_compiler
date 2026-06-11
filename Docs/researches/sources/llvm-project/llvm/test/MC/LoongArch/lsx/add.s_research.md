# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/add.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/add.s`
Purpose: verifies LSX `vadd.{b,h,w,d,q}` encodings and round-trip disassembly. Role: baseline LSX vector-add opcode coverage. Study note: this mirrors LASX `add.s` closely, so it is useful for comparing 128-bit vs 256-bit vector front-ends.
