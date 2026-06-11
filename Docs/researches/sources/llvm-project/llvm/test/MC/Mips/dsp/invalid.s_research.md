# Research: sources/llvm-project/llvm/test/MC/Mips/dsp/invalid.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/dsp/invalid.s`
Negative MC test for base MIPS DSP parsing/validation under `-mattr=dsp`. It exercises immediate-range diagnostics for `extp*`, `extr*`, shift ops, `shilo`, `repl.*`, `rddsp`, and `wrdsp`, with `FileCheck` matching exact error classes like 3/4/5-bit unsigned and 6/10-bit signed/unsigned immediates. Dependency surface is `llvm-mc` error text only; risk is brittleness to wording/column changes, but it anchors operand validation behavior for DSP encodings.
