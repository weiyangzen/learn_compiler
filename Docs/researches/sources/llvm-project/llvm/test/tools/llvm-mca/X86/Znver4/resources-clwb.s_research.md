# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-clwb.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-clwb.s`
Purpose: same structure as `clflushopt`, but for `clwb (%rax)`. Important expectations are identical in shape: 1 uOp, latency 5, throughput 0.33, both load/store flags set, and side effects marked `U`. Integration role: confirms `llvm-mca` does not treat write-back cache-management as an ordinary load/store. Study note: this is effectively a semantic regression test as much as a performance-model test.
