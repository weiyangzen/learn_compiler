# Research: sources/llvm-project/llvm/test/MC/Mips/crc/invalid64.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/crc/invalid64.s`
Purpose: 64-bit analogue of CRC negative coverage for `crc32d` and `crc32cd`. Important symbols/configuration: same matching-register rule plus operand count/type checks under `mips64r6 +crc`. Integration role: ensures the 64-bit-only opcodes follow the same validation model; risk is inconsistent parser behavior between 32-bit and 64-bit CRC families.
