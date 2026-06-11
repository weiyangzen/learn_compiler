# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-clflushopt.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-clflushopt.s`
Purpose: minimal regression for `clflushopt`. Important configuration: one memory form under `-instruction-tables`, asserted as 2 uOps with both `MayLoad` and `MayStore`, side effects `U`, 2-cycle latency, 1.00 throughput. Dependencies/integration: checks the instruction-table metadata path as much as the scheduler model. Risks/study notes: cache-management ops often receive coarse modeling; this file mainly guards classification and resource presence, not real hardware timing fidelity.
