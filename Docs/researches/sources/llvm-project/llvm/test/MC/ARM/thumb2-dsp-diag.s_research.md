# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-dsp-diag.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-dsp-diag.s`
Purpose: validates DSP instruction gating on `thumbv7em` and rejects them on `thumbv7m`, while also checking a rotate form (`sxtb16 ... ror #8`) that is valid only with DSP support. Key mnemonics are `sxtab`, `sxtah`, `uxtab16`, `uxtb16`. Integration role is feature predicate enforcement plus encoding on the DSP-enabled profile.
