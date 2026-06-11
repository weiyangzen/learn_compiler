# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/fma3-read-after-ld-1.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/fma3-read-after-ld-1.s`
Purpose: cross-CPU dependency test for `vfmadd213ps (%rdi), %xmm1, %xmm2` when `%xmm1` is produced immediately before by `vaddps`. It fixes total cycles, uOps, throughput, and timeline on Intel and Zen, with Zen modeled as 2 uOps and a longer overall latency chain. Study note: this is about memory-operand FMA scheduling with a live multiplicand/addend dependency.
