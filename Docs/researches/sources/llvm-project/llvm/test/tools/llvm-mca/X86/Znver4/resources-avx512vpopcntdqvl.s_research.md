# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vpopcntdqvl.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vpopcntdqvl.s`
Purpose: VL counterpart for `vpopcntd/q`, spanning `xmm` and `ymm` widths plus mask and broadcast variants. Important differences from the `zmm` file: `xmm` register forms are 1 uOp, latency 2, throughput 1.00, while `ymm` register forms are 1 uOp, latency 1, throughput 0.25; memory forms for both stay latency 8 and throughput 0.50. Integration role: captures width-dependent scheduler asymmetry that would be easy to regress if VL reused full-width defaults. Risk/study note: the surprising `ymm`-faster-than-`xmm` result is the main thing to preserve and re-check during scheduler changes.
