# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dot-product.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dot-product.s`
Purpose: models a simple dot-product reduction using `vmulps` and two `vhaddps`, highlighting that horizontal add is multi-uop and expensive. Important configuration is timeline mode with 300 iterations; `vhaddps` is checked as 3 uOps, 11-cycle latency, and the main throughput limiter. Integration role is FP reduction regression coverage; risk is brittleness around `vhaddps` decomposition and FPU resource assignments.
