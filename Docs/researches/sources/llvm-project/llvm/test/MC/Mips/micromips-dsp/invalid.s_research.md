# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/invalid.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/invalid.s`
- Purpose: invalid-operand tests for microMIPS DSP immediates and removed instructions.
- Key config: microMIPS + DSP on `mips32r6`.
- Important symbols: `repl.ph`, `shll.*`, `shra.*`, `shrl.qb`, `shilo`, `bposge32`; some `FIXME` lines are intentionally disabled.
- Integration role: locks immediate-width diagnostics and feature removal behavior.
- Risks/study notes: comments show known validation gaps for some `uimm5` cases; `bposge32` is called out as removed in Release 6.
