# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/barrier_output.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/barrier_output.s`
Purpose: verifies `-show-barriers` adds `LoadBarrier` and `StoreBarrier` columns to Instruction Info. It classifies `lfence` as load barrier, `sfence` as store barrier, `mfence` as both, while `clflush` and `maskmovdqu` remain ordinary side-effecting memory ops without barrier markers. Integration role: report-schema coverage for barrier annotations.
