# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-func-addr.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-func-addr.s`
- Purpose: ensures function and local labels in microMIPS mode produce plain `R_MIPS_32` relocations when emitted via `.4byte`.
- Important symbols/config: `.set micromips`, function symbol `bar`, local label `L1`, then `.data` with `.4byte bar` and `.4byte L1`; checked through `llvm-readobj -r`.
- Integration/risk/study notes: covers symbol-address emission rather than instruction encoding; useful for studying whether microMIPS symbol tagging leaks into ordinary data relocations.
