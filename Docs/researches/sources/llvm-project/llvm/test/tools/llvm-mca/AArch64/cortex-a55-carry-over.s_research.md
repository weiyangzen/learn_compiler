# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/cortex-a55-carry-over.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/cortex-a55-carry-over.s`

- Purpose: regression for carry-over effects across loop iterations on Cortex-A55 using a short stack-prologue/epilogue-like sequence.
- Important symbols: `stp x29, x0, [sp, #-16]!`, `ldp x29, x0, [sp], #16`, `mov w0, wzr`, `ret`; the run uses `-timeline -iterations=2`.
- Dependencies/config: `llvm-mca -mtriple=aarch64 -mcpu=cortex-a55`; checks include instruction tables, resource pressure, and two-iteration timeline.
- Integration role: validates that `llvm-mca` correctly pipelines the second iteration rather than treating each iteration as isolated. The timeline shows the second iteration starting before the first fully drains.
- Risks: tiny test, so it only samples one memory/load/store/branch mix. It is sensitive to any Cortex-A55 model changes in load latency, pair-op uOps, or branch unit accounting.
- Study notes: `ldp` dominates latency here (`3 uOps`, latency `5`, load resource pressure `2.00` per iteration). `mov wzr` and `ret` are included to ensure non-memory instructions continue to schedule cleanly around the carry-over behavior.
