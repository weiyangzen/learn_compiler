# Research: sources/llvm-project/llvm/test/MC/ARM/mve-fp-registers.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-fp-registers.s`
Purpose: matrix test for which FP register operations are available under no-FP, FP32, FP64, FP16, and integer-only MVE configurations. Important symbols include `vldmia/vstmia`, `vpush/vpop`, `vldr/vstr` for `.16`, scalar and double `vmov`, lane moves, and `vmrs apsr_nzcv, fpscr`; dependencies are many `RUN` lines across feature sets. Integration role is feature-model validation for shared FP-register instructions; risk is subtle because some register operations are available via MVE even without scalar FP.
