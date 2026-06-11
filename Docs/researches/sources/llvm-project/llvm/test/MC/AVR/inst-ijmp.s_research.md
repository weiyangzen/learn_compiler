# Research: sources/llvm-project/llvm/test/MC/AVR/inst-ijmp.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-ijmp.s`
Single-opcode test for `ijmp` behind `-mattr=ijmpcall`. It validates encoder/disassembler agreement on `[0x09,0x94]`; useful study note is that AVR jump/call feature bits are tested independently from base parsing.
