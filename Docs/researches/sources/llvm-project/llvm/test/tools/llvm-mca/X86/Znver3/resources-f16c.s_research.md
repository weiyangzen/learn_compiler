# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-f16c.s

Source group: `group-007167-ecdd0182365b`
Grouped report: `Docs/researches/groups/group-007167-ecdd0182365b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-f16c.s`
- Purpose: tests Zen 3 modeling for F16C conversion instructions between FP16 and FP32.
- Important configuration: covers `vcvtph2ps` and `vcvtps2ph` in XMM/YMM and load/store forms, with the immediate rounding-control operand fixed to `$0` for `vcvtps2ph`.
- Important symbols/data: `vcvtph2ps` is 1 uOp for XMM and 2 uOps for YMM register forms; memory-source forms have much higher latency (`10`/`11`). `vcvtps2ph` store forms are marked `MayStore` and add store-port/resource pressure.
- Dependencies/integration: validates vector-conversion scheduling in llvm-mca’s Znver3 tables and its reporting of memory vs register costs.
- Risks: only one immediate value is exercised; the file assumes the printer output format for immediates and width selection remains stable.
- Study notes: FP conversion work is concentrated on `Zn3FP2`, `Zn3FP3`, and `Zn3FP45`; store forms also consume `Zn3FPSt` plus `Zn3Store`, making this a good compact reference for mixed compute/store vector ops.
