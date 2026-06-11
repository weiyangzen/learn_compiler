# Research: sources/llvm-project/llvm/test/MC/X86/apx/or-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/or-att.s`
Very broad AT&T matrix for `or` covering immediate small/full encodings, reg/mem and mem/reg directions, `{evex}` and `{nf}`, and APX 3-operand destination forms across byte/word/dword/qword sizes. This is one of the most important files in the subset because it hits opcode families `0x80/0x83/0x81/0x08/0x09/0x0a/0x0b`, extended regs, and disp32 addressing; risk is high brittleness from `ERROR-COUNT-104` and many exact-byte assertions.
