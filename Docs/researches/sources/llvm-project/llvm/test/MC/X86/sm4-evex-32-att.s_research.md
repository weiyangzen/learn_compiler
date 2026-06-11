# Research: sources/llvm-project/llvm/test/MC/X86/sm4-evex-32-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm4-evex-32-att.s`
Purpose: 32-bit EVEX/AVX512-style SM4 coverage, testing `zmm` forms plus forced `{evex}` encodings for `ymm` and `xmm` widths. Important symbols: `{evex}`, `zmm3/zmm2`, and EVEX disp8 limits `8128/-8192` vs `4064/-4096` and `2032/-2048`. Integration role: verifies EVEX width-dependent tuple scaling and explicit EVEX selection; risk is falling back to VEX or mis-scaling compressed displacements.
