# Research: sources/llvm-project/llvm/test/MC/Mips/dspr2/invalid.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/dspr2/invalid.s`
Negative assembler test for DSP R2-only instructions enabled by `-mattr=+dspr2`. It validates immediate bounds for `append`, `balign`, `precr_sra*.ph.w`, `prepend`, `shra*.qb`, and `shrl.ph`, ensuring R2 operand validators reject out-of-range literals with the expected bit-width message. Dependency is pure MC diagnostics; study note: this is specifically about added DSPR2 operand classes, not baseline DSP parsing.
