# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-dspr2/valid.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dspr2/valid.s`
- Purpose: positive encoding suite for microMIPS DSPR2 instructions.
- Key config: microMIPS + DSPR2 on `mips32r6`, `.set noat`.
- Important symbols: extends DSP coverage with additional halfword/byte arithmetic, packing, prepend/append, `balign`, `mulsa.w.ph`, extra compare variants, and DSP accumulator ops.
- Integration role: canonical encoding coverage for the DSPR2 extension set.
- Risks/study notes: overlaps substantially with DSP valid coverage but adds DSPr2-only mnemonics; useful to compare directly with the invalid file to see operand restrictions.
