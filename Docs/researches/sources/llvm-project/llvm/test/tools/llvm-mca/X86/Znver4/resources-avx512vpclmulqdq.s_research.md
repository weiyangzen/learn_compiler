# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vpclmulqdq.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vpclmulqdq.s`
Purpose: scheduler test for full-width AVX-512 carry-less multiply `vpclmulqdq` on Znver4. It covers only register and memory forms with an immediate selector, keeping the case matrix small. Important checks: both forms decode to 4 uOps; register latency is 4 and memory latency is 11, both at throughput 1.50, with FP0/FP1 dominating execution and memory adding FP45 plus load/LSU pressure. Integration role: protects a nontrivial multi-uOp crypto-style vector instruction model. Risk/study note: because there are only two forms, any unexpected width- or masking-specific behavior would have to be caught elsewhere.
