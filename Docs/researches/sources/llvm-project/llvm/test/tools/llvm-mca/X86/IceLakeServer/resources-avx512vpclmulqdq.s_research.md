# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vpclmulqdq.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vpclmulqdq.s`
Purpose: checks Ice Lake Server scheduling for AVX-512 `vpclmulqdq` ZMM carry-less multiply. Important symbols/config: immediate form `$11`, register and memory source variants, `-mcpu=icelake-server`. Dependencies/integration: ensures the AVX-512 VPCLMULQDQ instruction reuses the same scheduler assumptions as scalar/XMM PCLMUL-style ops but in ZMM encoding. Risks/study notes: only one immediate and one width are tested, so encoding coverage is narrow; the key asserted behavior is 1 uOp/6-cycle reg latency vs 2 uOps/12-cycle mem latency with load-port pressure plus Port5 compute.
