# Research: sources/llvm-project/llvm/test/MC/Mips/mips-alu-instructions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-alu-instructions.s`
- Purpose: non-microMIPS baseline MIPS32r2 test for arithmetic/logical encodings and shorthand aliases.
- Important symbols/config: covers logical ops, shifts/rotates, `clo/clz`, `ins`, `wsbh`, arithmetic/add/sub variants, HI/LO multiply-accumulate instructions, `rdhwr`, and shorthand forms like `add $9, 10` or `and $5, $6`.
- Integration/risk/study notes: useful contrast with microMIPS tests because it exercises the same semantic families under standard MIPS encodings and alias rules.
