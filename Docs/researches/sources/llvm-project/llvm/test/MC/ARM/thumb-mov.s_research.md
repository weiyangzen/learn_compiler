# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-mov.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-mov.s`
Purpose: exercises Thumb `mov`/`movs` parsing, aliasing, and encoding around `sp`/`pc`, including ARMv7 vs ARMv8 differences and the `movs pc, lr` alias to `subs pc, lr, #0` or `eret`. Key coverage is split by `thumbv7`/`thumbv8` RUN lines and `CHECK-V7`/`CHECK-V8` prefixes. Integration role is MC assembler diagnostics plus encoder selection (`tMOVr`, `t2MOVr`); risk is high brittleness because stdout/stderr ordering and near-miss diagnostic text are asserted exactly.
