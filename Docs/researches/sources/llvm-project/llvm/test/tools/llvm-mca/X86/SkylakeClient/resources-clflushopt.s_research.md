# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-clflushopt.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-clflushopt.s`
Single-instruction test for `clflushopt (%rax)` on Skylake. It exists mainly to assert that `llvm-mca` marks the instruction as both load- and store-affecting and as having side effects (`U`), with a 2-uOp model and explicit port usage. Integration role is narrow but important: cache-management instructions are easy to omit or misclassify in scheduling metadata. Risk is mostly semantic bookkeeping rather than datapath math.
