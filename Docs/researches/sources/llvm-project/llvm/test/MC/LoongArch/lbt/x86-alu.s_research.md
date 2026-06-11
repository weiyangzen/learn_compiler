# Research: sources/llvm-project/llvm/test/MC/LoongArch/lbt/x86-alu.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lbt/x86-alu.s`
Purpose: broad encode/decode regression for x86-translation ALU helper instructions including add/sub/adc/sbc/inc/dec, logical ops, and multiply variants with signed/unsigned width forms. Role: protects MC support for the LBT x86 arithmetic emulation surface. Study note: the mnemonic taxonomy (`x86add.wu`, `x86mul.du`, etc.) encodes both source ISA flavor and width/signedness.
