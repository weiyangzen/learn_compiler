# Research: sources/llvm-project/llvm/test/MC/X86/apx/sbb-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/sbb-att.s`
Large AT&T regression for `sbb` covering immediate short/full forms, reg/mem and mem/reg directions, and APX 3-operand destination forms across all scalar sizes with i386 rejection. It is structurally similar to `or-att.s` but for carry-sensitive arithmetic opcodes (`0x80/0x83/0x81/0x18/0x19/0x1a/0x1b`); risk is high brittleness and, in this subset, there is no Intel twin to cross-check printed syntax.
