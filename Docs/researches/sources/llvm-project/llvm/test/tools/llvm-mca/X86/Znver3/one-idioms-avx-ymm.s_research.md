# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/one-idioms-avx-ymm.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/one-idioms-avx-ymm.s`
- Purpose: same one-idiom coverage as the XMM AVX file, but for YMM register width.
- Important symbols/configuration: four YMM regions using `vpcmpeq*` and `vpadd*`; same `-register-file-stats` and long-run throughput configuration.
- Dependencies: Znver3 AVX/YMM scheduling model, FP PRF tracking, and `FileCheck`.
- Integration role: verifies that widening from XMM to YMM does not change the modeled throughput, latency, or PRF pressure for these specific idioms on Znver3.
- Risks: width-specific scheduling regressions can appear only in YMM tables, especially around port usage or PRF pressure, so this file guards against silent divergence from the XMM behavior.
- Study notes: the expected outputs are nearly identical to the XMM AVX file, which is itself a useful assertion about width invariance for these instructions.
