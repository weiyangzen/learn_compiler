# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-clwb.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-clwb.s`
Purpose: counterpart regression for `clwb`. Important coverage: single memory form, but unlike `clflushopt` it is modeled as 1 uOp, 5-cycle latency, 0.50 throughput, still with `MayLoad`, `MayStore`, and side effects. Dependencies/integration: validates that `clwb` is not accidentally treated identically to `clflushopt`. Risks/study notes: because both instructions are cache writeback/flush class ops, the main study point is the model difference rather than syntax.
