# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips3.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips3.s`
- Purpose/coverage: extensive MIPS3-on-MIPS1 negative suite for 64-bit integer ALU/shift ops, FP long conversions, `dmfc1/dmtc1`, `lld/lwu`, and other MIPS3 additions.
- Integration/risk/study notes: several lines intentionally probe alias/parser variants (`dneg`, immediate-looking forms, shift spellings), so it exercises both opcode gating and operand-form resolution.
