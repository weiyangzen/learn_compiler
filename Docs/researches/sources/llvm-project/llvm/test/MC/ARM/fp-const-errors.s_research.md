# Research: sources/llvm-project/llvm/test/MC/ARM/fp-const-errors.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fp-const-errors.s`
Purpose: negative tests for floating-point immediate parsing and alias misuse. Important symbols are invalid `vmov.f32/f64` constants, misuse of hex-encoded immediates with `vmov.f*`, misuse of decimal FP immediates with `fconsts/fconstd`, and `vmov.i64` with a too-large literal. Integration role is parser/operand-class validation; risk is that diagnostics may change wording if immediate-decoding logic is refactored.
