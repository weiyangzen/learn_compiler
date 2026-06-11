# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-clflushopt.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-clflushopt.s`
- Purpose: single-instruction scheduling test for `clflushopt (%rax)` on Lunarlake-P.
- Important content: checked as 3 uOps, latency 2, reciprocal throughput 0.50, both `MayLoad` and `MayStore`, and `HasSideEffects (U)`.
- Integration/risk/study: this is important because cache-line flush instructions are side-effecting and easy to mis-model if treated like ordinary memory ops. Port pressure is distributed across several scalar ports plus store-address/store-data style resources, reflecting its non-ALU nature.
