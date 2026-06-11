# Research: sources/llvm-project/llvm/test/MC/ARM/arm-thumb-cpus.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-thumb-cpus.s`
Purpose: negative mode-switch test for `.thumb`, `.arm`, `.code 16`, and `.code 32` on targets that lack one execution state. Important config: `not llvm-mc` runs and distinct prefixes for ARM-only vs Thumb-only; integration role: validates target capability gating and diagnostics for explicit mode directives; risk/study note: it also asserts no error on mixed-capability targets with `CHECK-ARM-THUMB-NOT`.
