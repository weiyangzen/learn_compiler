# Research: sources/llvm-project/llvm/test/MC/Mips/crc/valid64.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/crc/valid64.s`
Purpose: positive encoding coverage for 64-bit CRC instructions. Important symbols/configuration: `crc32d` and `crc32cd` on MIPS64r6 with expected encodings. Integration role: ensures 64-bit CRC extensions are wired through independently of the 32-bit forms; risk is missing opcodes despite enabled feature bits.
