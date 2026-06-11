# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincd.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincd.s`
Positive `sqincd` matrix; it covers scalar `x`, mixed `x/w`, vector `.d`, aliasing, pattern tables, and legal `movprfx` use before vector forms. The file is structurally almost identical to `sqdecd.s`, making it a useful opcode-delta comparison target.
