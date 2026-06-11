# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vbmivl.s

Source group: `group-007109-d7ceb5707390`
Grouped report: `Docs/researches/groups/group-007109-d7ceb5707390_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vbmivl.s`
Purpose: VL version of the VBMI test, covering XMM/YMM `vpermb`, `vpermi2b`, `vpermt2b`, and `vpmultishiftqb`. Important symbols are the width-dependent broadcast loads for `vpmultishiftqb` (`{1to2}` and `{1to4}`), the mask/zero-mask variants, and the exact resource distribution between `SBPort5`, `SBPort1`, and load ports. Integration role: this guards AVX-512VL scheduler data separately from the ZMM-only VBMI file, catching regressions where VL forms diverge from full-width expectations. Risks: as with the ZMM version, masked forms are assumed performance-equivalent to unmasked forms, so the test will need expansion if modeling becomes mask-sensitive. Study notes: the byte-permute instructions remain 1-cycle port-5 operations regardless of width, while `vpmultishiftqb` keeps its distinct 0.50 throughput and port1+5 split; XMM memory forms are modeled one cycle lower latency than YMM memory forms.
