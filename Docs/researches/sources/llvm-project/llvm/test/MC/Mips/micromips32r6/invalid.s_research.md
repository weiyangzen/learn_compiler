# Research: sources/llvm-project/llvm/test/MC/Mips/micromips32r6/invalid.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips32r6/invalid.s`
- Purpose: exhaustive invalid-input suite for microMIPS32r6 plus EVA.
- Important symbols/config: covers r6-only branch families (`beqzc16`, `bgec`, `beqc`, `bc1eqzc`, `bc2nezc`, etc.), immediate/range checks, compressed forms, coprocessor transfers, memory ops, jalr source/dest conflicts, feature-gated legacy instructions (`movn/movz`, `madd` family), and floating-point operand validation.
- Integration/risk/study notes: important for r6 semantic differences from baseline microMIPS; many failures assert specific diagnostic classes like “branch target out of range”, “branch to misaligned address”, or “instruction requires a CPU feature not currently enabled”.
