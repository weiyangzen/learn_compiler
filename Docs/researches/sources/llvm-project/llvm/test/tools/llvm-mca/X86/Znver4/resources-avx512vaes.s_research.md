# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vaes.s

Source group: `group-007177-355f50012bd9`
Grouped report: `Docs/researches/groups/group-007177-355f50012bd9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vaes.s`
- Purpose: Zen 4 MCA regression for full-width AVX-512 VAES encrypt/decrypt rounds.
- Configuration: `llvm-mca` over `vaesdec`, `vaesdeclast`, `vaesenc`, and `vaesenclast` `zmm` register and memory forms.
- Important symbols: the four VAES round instructions; checks cover instruction metrics plus resource pressure concentrated on `Zn4FP0`, `Zn4FP1`, and, for memory forms, `Zn4FP45` and load resources.
- Dependencies/integration role: protects the scheduler model used by crypto-oriented codegen and performance analysis for AVX-512 AES kernels.
- Visible performance patterns: all register forms are `1` uop, latency `4`, throughput `0.50`; memory forms add `7` cycles of latency and the usual LSU/load pressure.
- Risks/study notes: the test is intentionally narrow and only covers unmasked forms, so it is a pure timing/resource lock for these four mnemonics rather than syntax coverage.
