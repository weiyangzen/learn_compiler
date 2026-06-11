# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-clwb.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-clwb.s`
- Purpose: single-instruction Lunarlake-P test for `clwb (%rax)`.
- Important content: also modeled as 3 uOps with both load/store flags and side effects, but with longer checked latency (5 vs `clflushopt`’s 2) at the same throughput 0.50.
- Integration/risk/study: this distinguishes write-back vs flush-optimized cache maintenance in the scheduler model. The port pattern matches `clflushopt`, so the main scheduler distinction here is latency rather than execution-resource shape.
