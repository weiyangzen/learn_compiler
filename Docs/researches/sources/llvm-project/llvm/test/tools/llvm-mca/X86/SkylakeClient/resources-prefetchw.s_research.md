# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-prefetchw.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-prefetchw.s`
Small cache-hint test for `prefetch` and `prefetchw`. Important checks are that both are marked as touching both load/store dimensions, yet remain single-uOp, 5-cycle, 0.50-throughput operations using only load ports 2/3. Integration role is semantic classification of prefetch hints inside `llvm-mca`. Risk is mostly around side-effect classification and consistency with other prefetch-family tests.
