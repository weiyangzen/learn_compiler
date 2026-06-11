# Research: sources/llvm-project/llvm/test/MC/Mips/micromips/valid.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips/valid.s`
- Purpose: large positive conformance suite for baseline microMIPS plus EVA aliases, compressed forms, FPU, branches, and relocatable instruction families.
- Important symbols/config: `-mattr=micromips,eva`, `.set noat`; covers compressed stack ops, 16-bit ALU/load-store, jump aliases, base integer/FPU ops, EVA memory ops, compare predicates, synchronization, branch families, and many alias normalizations, often with explicit `MCInst` name checks.
- Integration/risk/study notes: this is effectively the canonical “feature tour” for baseline microMIPS assembly; changes in parser aliasing, operand defaults, or instruction preference usually surface here first.
