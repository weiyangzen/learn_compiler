# Research: sources/llvm-project/llvm/test/MC/Mips/crc/invalid.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/crc/invalid.s`
Purpose: negative operand validation for 32-bit CRC instructions and feature naming. Important symbols/configuration: `crc32{b,h,w}` and `crc32c{b,h,w}` require source and destination to match, reject bad operand types/counts, and unknown mnemonics like bare `crc32` stay rejected. Integration role: covers both semantic operand rules and instruction-table surface area; risk is accepting noncanonical three-register forms.
