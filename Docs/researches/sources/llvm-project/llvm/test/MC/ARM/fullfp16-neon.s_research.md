# Research: sources/llvm-project/llvm/test/MC/ARM/fullfp16-neon.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16-neon.s`
Purpose: positive encoding coverage for NEON/vector FullFP16 in ARM and Thumb. Important configuration is `armv8a-none-eabi` or `thumbv8a-none-eabi` with `+fullfp16,+neon`; symbols span arithmetic, lane ops, compares, reciprocal helpers, integer conversions, and `vrint*`. Integration role is vector FP16 encoding validation across both ISAs; risk is width/endianness confusion because many instructions differ only in a few opcode bits.
