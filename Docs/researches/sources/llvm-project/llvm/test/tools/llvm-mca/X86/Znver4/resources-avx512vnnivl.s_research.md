# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vnnivl.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vnnivl.s`
Purpose: same VNNI coverage as above, but for AVX-512VL `xmm` and `ymm` forms. The file explicitly checks `{1to4}` and `{1to8}` broadcasts and masked/zero-masked variants, still under `-mcpu=znver4`. Important outputs: register-only ops remain 1 uOp, latency 4, throughput 2.00, while all memory/broadcast variants are 1 uOp, latency 10, throughput 0.50, so the VL model is materially faster in reciprocal throughput than the `zmm` file. Integration role: verifies lane-width-sensitive scheduling entries rather than assuming the full-width model applies to VL encodings. Study note: a useful comparison against `resources-avx512vnni.s` is that width affects throughput but masking still does not.
