# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-add-sequence.s

Source group: `group-007013-75a3c7db4660`
Grouped report: `Docs/researches/groups/group-007013-75a3c7db4660_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-add-sequence.s`
Purpose: small Cortex-A55 scheduling smoke test for a short integer `add` dependency chain, including an immediate with `lsl #12`.

Important symbols/configuration: `RUN` uses `llvm-mca -mtriple=aarch64 -mcpu=cortex-a55 --timeline --iterations=2`. The four instructions are `add w2, w3, #1`, `add w4, w3, #2, lsl #12`, `add w0, w4, #3`, `add w1, w0, #4`. Checks assert 1 uOp, latency 3, throughput 0.50 for each add, with pressure split across the two `CortexA55UnitALU` resources.

Dependencies/integration role: depends on the A55 ALU scheduling model and timeline printer. It acts as a focused regression for integer-add modeling, dual-ALU resource balancing, and visible dependency propagation across iterations.

Risks: sensitive to latency/throughput tuning and even minor scheduling policy changes. Because the sequence is tiny, a single model change shifts most reported totals.

Study notes: `w2` and `w4` both depend on `w3` but are independent of each other; only `w4 -> w0 -> w1` forms the critical chain. The resource table shows alternating ALU usage, which is the core thing this test is pinning down.
