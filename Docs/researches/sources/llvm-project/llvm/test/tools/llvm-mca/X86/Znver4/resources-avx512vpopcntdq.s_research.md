# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vpopcntdq.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vpopcntdq.s`
Purpose: Znver4 resource test for full-width AVX-512 population-count instructions `vpopcntd` and `vpopcntq`. It exercises register, memory, broadcast, masked, and zero-masked forms. Important expectations: all forms are 1 uOp; register latency is 1 with throughput 0.50, while memory/broadcast forms have latency 8 and keep throughput 0.50. Integration role: verifies a wide vector integer instruction that spreads pressure across FP0-FP3 and FP45, with masking modeled as neutral. Study note: the checked resource pressure shows this is treated more like a vector integer/FP-pipeline op than a scalar ALU instruction.
