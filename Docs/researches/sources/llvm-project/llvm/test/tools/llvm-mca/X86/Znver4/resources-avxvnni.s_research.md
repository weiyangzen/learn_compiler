# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avxvnni.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avxvnni.s`
Purpose: Znver4 VEX-encoded VNNI test for `xmm`/`ymm` `vpdp*` forms without AVX-512 masking semantics. The file explicitly prefixes instructions with `{vex}` to force the encoding family under test. Important expectations: register forms are 1 uOp, latency 4, throughput 2.00; memory forms are latency 10 with much better throughput at 0.50. Integration role: separates AVX VNNI scheduling from AVX-512 VNNI/VL scheduling, so encoding-specific tables are exercised. Study note: compare with the AVX-512 files to see that masking is absent but the underlying dot-product execution resources are similar.
