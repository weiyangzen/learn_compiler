# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/simple-test-cortex-a9.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/simple-test-cortex-a9.s`
- Purpose: minimal Cortex-A9 summary/instruction-table regression using a single VFP add repeated 100 times.
- Important visible checks: `vadd.f32 s0, s2, s2` is `1` uOp, latency `4`, throughput `1.00`; total cycles are `105`, IPC `0.95`, block throughput `1.0`. Resource pressure is assigned to `A9UnitAGU` and `A9UnitFP`.
- Integration/risk/study notes: this is a small end-to-end sanity check for A9 modeling and summary math. It is brittle to scheduler tweaks because totals and resource assignment are asserted exactly.
