# Research: sources/llvm-project/llvm/test/MC/Mips/dspr2/valid.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/dspr2/valid.s`
Large positive encoding matrix for DSPR2, extending the DSP baseline with R2-specific mnemonics like `addqh*`, `append`, `balign`, `cmpgdu.*`, `dpa*x*`, `mulq_s.w`, `precr_sra*`, `shra.qb`, `shrav.qb`, `subqh*`, and `subuh_r.qb`. It relies on `llvm-mc -mattr=dspr2` and `FileCheck` exact encodings, including canonical printing for register aliases and immediate endpoints. Integration role is feature-gate and encoding regression coverage for the R2 ASE; risk is maintenance cost because one file mixes many unrelated instruction families.
