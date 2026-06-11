# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/stmxcsr-ldmxcsr.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/stmxcsr-ldmxcsr.s`
- Purpose: regression test, explicitly noted as coming from PR48024, for MXCSR store/load sequencing and the resulting timeline behavior on BtVer2.
- Important configuration: `-timeline -timeline-max-iterations=3` with a six-instruction stack-based sequence around `stmxcsr` and `ldmxcsr`; checks steady-state totals over 100 iterations, resource pressure, per-iteration timeline slices, and average wait times.
- Dependencies and integration: depends on correct modeling of side-effecting SSE control-state instructions, stack-memory dependencies, and the interaction with a following `retq`.
- Risks: one of the most brittle files here because it asserts not just throughput but long, exact pipeline/timeline behavior. Any change to load/store forwarding, retirement, or special-instruction treatment can move many check lines.
- Study notes: `stmxcsr` and `ldmxcsr` are modeled asymmetrically (`stmxcsr` store-side side effect, `ldmxcsr` load+store side effect). The sequence intentionally creates a memory dependency chain through stack slots, so it is a good file for understanding BtVer2’s queueing and retirement behavior under serialized control-state traffic.
