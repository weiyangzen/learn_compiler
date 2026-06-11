# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/valid-micromips32r3.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/valid-micromips32r3.s`
- Purpose: positive feature test proving `bposge32` is accepted on an older ISA level.
- Key config: `mips32r3` + microMIPS + DSP.
- Important symbols: single instruction `bposge32 342`.
- Integration role: complements the R6 invalid tests by pinning feature availability to CPU revision.
- Risks/study notes: very targeted; this is a feature-gating regression check.
