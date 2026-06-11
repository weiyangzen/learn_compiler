# Research: sources/llvm-project/llvm/test/MC/Mips/crc/valid.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/crc/valid.s`
Purpose: positive encoding coverage for 32-bit CRC instructions. Important symbols/configuration: `crc32{b,h,w}` and `crc32c{b,h,w}` with matching source/destination registers and exact byte encodings. Integration role: opcode-table regression coverage once the feature is enabled; risk is swapped funct fields or incorrect instruction aliasing.
