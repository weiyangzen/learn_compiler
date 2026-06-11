# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-zero-dependency.s

Source group: `group-007045-2520fd63454e`
Grouped report: `Docs/researches/groups/group-007045-2520fd63454e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-zero-dependency.s`

- Purpose: minimal Neoverse V1 test for a zero- or near-zero dependency chain: `mov x0, x1` followed by `cmp x0, #4`. It verifies that the move does not materially delay the compare.
- Important symbols/configuration: `RUN: llvm-mca -mtriple=aarch64 -mcpu=neoverse-v1 --timeline --timeline-max-iterations=4 < %s | FileCheck %s`. Unlike the writeback file, this one checks instruction info and resource pressure in addition to totals and timeline.
- Visible model expectations: `mov x0, x1` is 1 uOp, latency `0`, throughput `0.13`, and shows no resource pressure; `cmp x0, #4` is 1 uOp, latency `1`, throughput `0.33`, and consumes only the listed V1 units in the resource tables.
- Integration role: this is a focused regression test for rename/move-elimination-style behavior and for how a zero-latency producer feeds a flag-setting consumer in the Neoverse V1 model.
- Timeline study note: the repeated iterations show `mov` retiring immediately (`DR` / `D--R`) while `cmp` consistently carries the execution work. The total block throughput of `0.3` and IPC/uOps-per-cycle of `5.41` are the headline invariants.
- Risks: any change to how the scheduler models zero-latency register moves, flag production, or `cmp` resource mapping will change several checked sections at once. Because the test is tiny, even small backend shifts are very visible.
