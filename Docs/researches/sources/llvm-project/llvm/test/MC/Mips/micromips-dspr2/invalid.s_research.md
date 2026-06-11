# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-dspr2/invalid.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dspr2/invalid.s`
- Purpose: invalid-operand and removed-feature tests for DSPR2-specific microMIPS instructions.
- Key config: microMIPS + DSPR2 on `mips32r6`.
- Important symbols: `balign`, `shra.qb`, `shrl.ph`, `append`, `mulsa.w.ph`, `mulsaq_s.w.ph`, `bposge32`.
- Integration role: guards operand-range checks and special register restrictions in DSPR2 parsing.
- Risks/study notes: some failures are semantic (`invalid operand for instruction`) rather than width-based immediates.
