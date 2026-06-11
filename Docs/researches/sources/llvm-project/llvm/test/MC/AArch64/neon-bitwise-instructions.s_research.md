# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-bitwise-instructions.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-bitwise-instructions.s`
Purpose: encoding coverage for NEON logical and bit-select operations. Key instructions are `and/orr/eor`, `bit/bif/bsl`, and inverted forms `orn/bic`; integration is vector logical opcode mapping, with risk around opcodes that differ only by a few high bits.
