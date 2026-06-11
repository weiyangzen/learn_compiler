# Research: sources/llvm-project/llvm/test/MC/Mips/eva/valid_R6.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/eva/valid_R6.s`
Positive encoding coverage for EVA on `mips32r6`/`mips64r6` with `+eva`. It includes valid 9-bit offset examples for extended loads/stores, `cachee`, `prefe`, and R6-valid `tlbinv/tlbinvf`, while notably excluding removed `lwle/lwre/swle/swre`. Integration role is exact encoding and printing coverage for the R6 subset of EVA.
