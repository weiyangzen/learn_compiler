# Research: sources/llvm-project/llvm/test/MC/ARM/mve-minmax.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-minmax.s`
Purpose: validates MVE min/max encodings across integer `vmin/vmax` and floating `vminnm/vmaxnm`, plus VPT-suffixed aliases (`vmint`, `vmine`) inside a `vpste` block. Dependencies/integration: splits behavior between `+mve` and `+mve.fp,+fp64`, using `CHECK-NOFP-NOT` to prove FP forms are rejected without MVE FP; main study point is that integer min/max belongs to base MVE while NaN-min/max is FP-gated.
