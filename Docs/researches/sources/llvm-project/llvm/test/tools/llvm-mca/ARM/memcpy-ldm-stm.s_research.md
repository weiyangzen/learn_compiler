# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/memcpy-ldm-stm.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/memcpy-ldm-stm.s`
- Purpose: a small Swift/ARM throughput-and-timeline test modeling a memcpy-like `ldm`/`stm` pair over 300 iterations.
- Important visible checks: `ldm r2!, {r3, r4, r5, r6, r12, lr}` is modeled as `3` uOps, latency `18`, throughput `2.00`, load; `stm r0!, ...` is `5` uOps, latency `1`, throughput `2.00`, store. The file also checks totals, block throughput `4.0`, resource pressure on Swift ports, timeline rows, and average wait times.
- Integration/risk/study notes: this is a targeted regression for Swift’s multi-register memory scheduling and timeline formatting. The most useful study point is the queueing behavior: `stm` waits much longer in the scheduler than `ldm`, showing copy throughput is dominated by the long-latency load/update side and resource contention rather than store execution latency alone.
