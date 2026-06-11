# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-clflushopt.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-clflushopt.s`
Purpose: single-case test for `clflushopt (%rax)` on Znver4. Important checks are semantic flags, not just throughput: it must report both `MayLoad` and `MayStore` plus `HasSideEffects (U)`. The instruction is modeled as 1 uOp, latency 5, throughput 0.33, consuming AGU and load-store resources. Integration role: guards side-effect handling in `llvm-mca` for cache-management instructions. Risk: this kind of test is easy to overlook because it has only one instruction, but the side-effect bits are ABI/tooling-relevant.
