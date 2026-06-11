# Research: sources/llvm-project/llvm/test/MC/Mips/crc/set-crc-directive.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/crc/set-crc-directive.s`
Purpose: checks `.set crc` enables CRC instruction parsing/encoding. Important symbols/configuration: `crc32b $1, $2, $1` must assemble with the expected encoding under MIPS32r6/MIPS64r6. Integration role: feature-toggle parser coverage; risk is ignoring local `.set` state.
