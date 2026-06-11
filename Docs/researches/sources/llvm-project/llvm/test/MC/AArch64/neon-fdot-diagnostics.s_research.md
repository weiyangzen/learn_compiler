# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-fdot-diagnostics.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-fdot-diagnostics.s`
Purpose: negative test for `fdot` operand typing and lane-range diagnostics under `not llvm-mc`. Important symbols are invalid shape combinations like destination `.2b` or source `.4b/.4s/.4h`, plus indexed-lane bounds `[-1]` and `[4]`; config uses `-mattr=f16f32dot` without `+`, so feature spelling is being exercised in addition to diagnostics. Integration role is parser/semantic validation for the half-to-single dot-product extension; risk is that it checks only a few bad forms and assumes diagnostic wording stability. Study note: indexed invalid-operand cases CHECK the echoed source without the lane suffix, showing how llvm-mc prints failing operands.
