# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/vld1-index-update.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/vld1-index-update.s`
- Purpose: Swift/ARM dependency-timing regression for NEON post-indexed loads, specifically the register writeback on `vld1.32`.
- Important visible checks: source comment states `r1` is updated in one cycle by `vld1.32`, allowing the next `add.w r1, r1, r12` to start one cycle later. `add` is `1` uOp/latency `1`/throughput `0.50`; `vld1.32 {d16, d17}, [r1]!` is `2` uOps/latency `4`/throughput `1.00` and loads.
- Integration/risk/study notes: this is a precise timing test for writeback semantics plus timeline rendering, so it is sensitive to any scheduler change around address-update readiness. The timeline and average-wait checks make it useful for studying recurrence behavior across iterations, not just isolated instruction costs.
