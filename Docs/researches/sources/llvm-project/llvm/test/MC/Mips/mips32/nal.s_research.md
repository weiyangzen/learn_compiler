# Research: sources/llvm-project/llvm/test/MC/Mips/mips32/nal.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32/nal.s`
Endianness-sensitive object/disassembly test for `nal`; it validates emitted bytes and that the delay slot is filled with `nop` in both little- and big-endian flows using `llvm-objdump`. The only symbol is `nal_test:`, and the main study note is that this is testing final machine code behavior, not just assembler text output.
