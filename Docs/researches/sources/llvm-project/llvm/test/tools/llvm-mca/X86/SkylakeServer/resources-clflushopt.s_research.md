# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-clflushopt.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-clflushopt.s`
- Purpose: single-instruction resource test for `clflushopt`.
- Important symbols/config: one assembly line plus checks asserting 2 uOps, load+store marking, side effects, and asymmetric pressure concentrated on ports 0/1/5/6.
- Dependencies/integration: exercises the memory-side-effect modeling path in `llvm-mca`, not just ordinary ALU scheduling.
- Risks/study notes: because it is a side-effecting cache-management instruction, the modeled numbers are more policy-sensitive than normal arithmetic ops.
