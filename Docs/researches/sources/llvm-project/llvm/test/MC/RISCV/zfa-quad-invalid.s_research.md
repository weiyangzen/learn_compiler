# Research: sources/llvm-project/llvm/test/MC/RISCV/zfa-quad-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zfa-quad-invalid.s`
Negative feature test for Zfa quad-precision instructions when `Q` is absent. It mirrors the half/double invalid files for `.q` forms of min/max, round/roundnx, and quiet comparisons. Integration role is straightforward feature gating for the quad subset. Risk: narrow scope, but necessary because `Q` support often lags in tooling. Study note: the three width-specific invalid files together define Zfa’s dependence on `Zfh`, `D`, and `Q`.
