# Research: sources/llvm-project/llvm/test/MC/LoongArch/lbt/arm-alu.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lbt/arm-alu.s`
Purpose: positive encoding/disassembly coverage for LoongArch binary-translation ARM ALU helper instructions like `armadd.w`, `armsub.w`, `armadc.w`, `armand.w`, `armor.w`, `armxor.w`, and `armnot.w`. Role: protects MC support for the LBT ARM emulation extension surface. Study note: these are not generic LoongArch arithmetic ops; they are extension opcodes with ARM-flavored semantics encoded in mnemonic names.
