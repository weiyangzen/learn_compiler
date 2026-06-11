# Research: sources/llvm-project/llvm/test/MC/ARM/neon-mul-accum-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-mul-accum-encoding.s`
Purpose: encoding coverage for multiply-accumulate/subtract families: `vmla`, `vmlal`, `vqdmlal`, `vmls`, `vmlsl`, and `vqdmlsl`, including scalar-by-lane forms. Important symbols/config: single `RUN` with Cortex-A8 ARM triple; checks differentiate integer vs float variants and signed vs unsigned long/saturating families, plus lane-index encodings like `d7[0..3]`. Dependencies/integration: validates ARM NEON opcode tables for widening, saturating, and lane forms and parser support for mixed `q`/`d[lane]` operands. Risks/study notes: good breadth for opcode families, but no invalid-lane or invalid-type diagnostics; studying the encodings shows the consistent `f2`/`f3` high-byte split between signed/unsigned or add/sub families.
