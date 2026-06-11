# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-crc32.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-crc32.s`
Purpose: checks CRC32 instructions are non-predicable even on ARMv8. Important symbols are condition-suffixed `crc32*` variants such as `crc32cbeq` and `crc32wle`. Integration role is predicability metadata for ARMv8 CRC extensions; low-risk but important for parser correctness.
